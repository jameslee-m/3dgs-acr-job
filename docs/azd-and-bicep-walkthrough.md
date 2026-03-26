---
title: "Azure Developer CLI and Bicep Walkthrough"
description: "High-level explanation of how azd and Bicep work together in this project, covering each provisioning step, every infrastructure module, the hook system, and the RBAC separation pattern."
ms.date: 2026-03-26
ms.topic: overview
---

## What This Guide Covers

This guide walks through how Azure Developer CLI (`azd`) and Bicep orchestrate the
infrastructure and deployment in this repository. It targets readers who are new to both
tools and want to understand what happens at each step when you run `azd provision`,
`azd deploy`, or the helper scripts.

By the end you will understand:

* What `azd` is and how it drives the deployment lifecycle
* What Bicep is and how it declares Azure resources
* How the two tools connect through `azure.yaml`, parameter files, and hooks
* What each Bicep module in this project creates and why
* Why RBAC is handled separately and what the helper scripts do

## Core Concepts

### Azure Developer CLI (azd)

`azd` is a command-line tool from Microsoft designed to streamline the full
develop-provision-deploy cycle for Azure applications. It works by reading a project
definition file (`azure.yaml`) and using it to coordinate infrastructure provisioning
(via Bicep or Terraform), container image building, and application deployment.

Key commands used in this project:

| Command | What it does |
| ------- | ------------ |
| `azd init` | Creates an `azd` environment. An environment is a named set of configuration values (region, resource names, feature flags) stored locally in `.azure/`. |
| `azd env set KEY VALUE` | Saves a configuration value into the current environment. These values feed into Bicep parameters at provision time. |
| `azd provision` | Deploys the Bicep templates, creating or updating all Azure resources. Also runs pre/post-provision hooks. |
| `azd deploy` | Pushes application code or container images to the provisioned resources. |
| `azd down` | Tears down all resources created by `azd provision`. |
| `azd env get-values` | Prints all environment values as `KEY=VALUE` pairs. Scripts use this to load outputs from provisioning (resource names, IDs). |

### Bicep

Bicep is a declarative language for defining Azure resources. You describe *what* you
want (a storage account, a container registry, a managed identity) and Azure Resource
Manager figures out *how* to create or update it. Bicep files compile down to ARM JSON
templates, but the Bicep syntax is much more readable.

Key Bicep concepts used in this project:

| Concept | What it means |
| ------- | ------------- |
| `param` | An input parameter. Values come from parameter files or the command line. |
| `var` | A local variable computed from parameters or other values. |
| `resource` | A declaration of an Azure resource to create or update. |
| `module` | A reference to another `.bicep` file, used to organize code into reusable pieces. |
| `output` | A value exported after deployment. `azd` captures these and saves them to the environment. |
| `targetScope` | Declares the deployment level. `'subscription'` means the template creates resource groups; `'resourceGroup'` means it creates resources inside an existing group. |
| `existing` | References a resource that already exists (created by another module) without re-creating it. |
| `dependsOn` | Declares an explicit ordering dependency between resources. |

## How azd and Bicep Connect

Three files tie everything together:

### azure.yaml

The project definition. It tells `azd` the project name, defines lifecycle hooks,
and can list services for deployment. In this project it looks like:

```yaml
name: 3dgs-processor
hooks:
  preprovision:
    shell: sh
    run: ./scripts/hooks/preprovision.sh
    continueOnError: true
  postprovision:
    shell: sh
    run: ./scripts/hooks/postprovision.sh
```

Services are commented out because this project uses a custom deploy script
(`scripts/deploy-job.sh`) instead of the default `azd deploy` behavior. The
hooks run shell scripts before and after provisioning.

### infra/main.bicep

The main Bicep template. `azd provision` deploys this file. It contains:

* Parameter declarations (inputs from the environment)
* Module references (one per Azure resource)
* Output declarations (values saved back to the `azd` environment)

### infra/main.parameters.json

Maps `azd` environment values to Bicep parameters. Each entry uses the
`${VARIABLE_NAME}` syntax to pull values from the `azd` environment. For example:

```json
{
  "environmentName": { "value": "${AZURE_ENV_NAME}" },
  "location": { "value": "${AZURE_LOCATION}" },
  "useGpu": { "value": "${USE_GPU=false}" }
}
```

The `=false` syntax provides a default when the variable is not set.

## What Happens When You Run `azd provision`

The command triggers a sequence of steps. Here is the full lifecycle:

```text
azd provision
  │
  ├── 1. preprovision hook (scripts/hooks/preprovision.sh)
  │      ├── Detects your Azure AD identity (principal ID)
  │      ├── Saves it to azd env as DEPLOYER_PRINCIPAL_ID
  │      └── Runs verify-rbac.sh (non-blocking warning if roles missing)
  │
  ├── 2. Bicep deployment (infra/main.bicep)
  │      ├── Creates the resource group
  │      ├── Deploys all modules in dependency order
  │      └── Saves outputs to azd env (resource names, IDs, endpoints)
  │
  └── 3. postprovision hook (scripts/hooks/postprovision.sh)
         ├── Builds the container image via ACR Tasks (remote, no local Docker)
         └── Updates the Container Apps Job to use the new image
```

### Step 1: preprovision hook

Before any infrastructure is created, `azd` runs `scripts/hooks/preprovision.sh`. This
script does two things:

1. Captures your Azure AD identity by running `az ad signed-in-user show` and saves
   the principal ID to the `azd` environment. Bicep uses this value to grant you
   (the deployer) permission to push images and manage blobs.

2. Runs `scripts/verify-rbac.sh` as a preflight check. On first run, RBAC roles
   won't exist yet, so it prints a warning and continues. This is informational
   only; it never blocks provisioning.

### Step 2: Bicep deployment

`azd` deploys `infra/main.bicep` to your Azure subscription. The template uses
`targetScope = 'subscription'`, which means it first creates a resource group and then
deploys modules inside it.

Each module creates one logical resource. The next section explains every module.

### Step 3: postprovision hook

After infrastructure exists, `azd` runs `scripts/hooks/postprovision.sh`. This script:

1. Calls `scripts/hooks/acr-build.sh` to build the container image remotely using
   ACR Tasks. The build context (`src/job/`) is uploaded to ACR, which builds the
   Docker image in the cloud. No local Docker installation is required. The
   resulting image reference (registry/repo:tag) is saved as `JOB_IMAGE` in the
   `azd` environment.

2. Updates the Container Apps Job to use the freshly built image by calling
   `az containerapp job update --image`.

## Infrastructure Modules Explained

The `infra/main.bicep` file calls six modules. Each module lives in `infra/modules/`
and manages a single Azure resource type.

### Resource Naming

All resource names use abbreviation prefixes from `infra/abbreviations.json` combined
with a unique token derived from the subscription, environment name, and region. For
example, a Container Registry gets the prefix `cr` and a Storage Account gets `st`.

This produces globally unique names without requiring manual naming.

### Module: managed-identity.bicep

Creates a User-Assigned Managed Identity (MI). This is the identity that the
Container Apps Job runs under. Instead of storing credentials, Azure uses this
identity object to authenticate the job to other services (ACR, Storage) through
RBAC role assignments.

Think of it as a service account. The job presents this identity when it needs to
pull an image from ACR or read/write blobs in storage.

* Creates: `Microsoft.ManagedIdentity/userAssignedIdentities`
* Key outputs: `principalId` (used in RBAC assignments), `clientId` (passed to the container as `AZURE_CLIENT_ID`), `resourceId` (attached to the job)

### Module: monitoring.bicep

Creates a Log Analytics workspace. This is the logging backend that collects
container logs, metrics, and diagnostic data from the Container Apps Environment.

When you run `./scripts/run-job.sh --logs`, the logs come from this workspace. The
30-day retention period means old logs are automatically cleaned up.

* Creates: `Microsoft.OperationalInsights/workspaces`
* Key outputs: `id` (referenced by the Container Apps Environment for log routing)

### Module: acr.bicep

Creates an Azure Container Registry (ACR) with the Basic SKU. ACR is a private
Docker registry hosted in Azure. Container images built by ACR Tasks are stored
here, and the Container Apps Job pulls images from here at runtime.

Admin user access is disabled. Authentication uses the Managed Identity with
an AcrPull role assignment.

* Creates: `Microsoft.ContainerRegistry/registries`
* Key outputs: `name`, `loginServer` (the registry URL, e.g., `crxyz123.azurecr.io`), `id`

### Module: storage.bicep

Creates a Storage Account with four blob containers: `input`, `output`,
`processed`, and `error`. These containers follow a job lifecycle pattern:

* `input`: upload data for the job to process
* `output`: the job writes results here
* `processed`: archive of completed inputs
* `error`: quarantine for failed inputs

Security settings enforce HTTPS-only traffic, TLS 1.2 minimum, and no public blob
access. A 7-day soft-delete retention policy protects against accidental deletion.

* Creates: `Microsoft.Storage/storageAccounts` with blob service and containers
* Key outputs: `name`, `id`, `connectionString` (used only in key-based fallback mode)

### Module: container-apps-env.bicep

Creates a Container Apps Environment, which is the hosting platform for
Container Apps and Container Apps Jobs. This is comparable to a Kubernetes cluster
in that it provides the runtime, networking, and scaling infrastructure.

The environment is configured with:

* Log Analytics integration for centralized logging
* A `Consumption` workload profile (serverless, pay-per-use)
* An optional GPU workload profile when `USE_GPU=true` (T4 or A100)

* Creates: `Microsoft.App/managedEnvironments`
* Key outputs: `id`, `name`, `gpuProfileName`

### Module: container-apps-job.bicep

Creates the Container Apps Job itself. This is the workload that actually runs
your container. Key characteristics:

* Trigger type is `Manual`, meaning it runs only when explicitly started (via
  `az containerapp job start` or `scripts/run-job.sh`)
* The job uses the Managed Identity to authenticate to ACR (for pulling images)
  and to Storage (for reading/writing blobs)
* Environment variables configure the processing paths (`INPUT_PATH`,
  `OUTPUT_PATH`, etc.) and backend settings
* Resource allocation varies: 2 CPU / 4 GiB for CPU workloads, 8 CPU / 56 GiB
  for GPU workloads
* Replica timeout is 7200 seconds (2 hours) with one retry on failure

The initial image is a placeholder (`containerapps-helloworld`) that gets replaced
by the postprovision hook with the actual GPU-check image built from `src/job/`.

* Creates: `Microsoft.App/jobs`
* Key outputs: `name`, `id`

### RBAC Modules (conditional)

Three RBAC-related modules run conditionally based on the `includeRbac` parameter:

1. `acr-pull-role.bicep` grants AcrPull to the Managed Identity on the Container
   Registry. This is required during provisioning because Container Apps validates
   registry credentials when creating the job.

2. `storage-blob-role.bicep` grants Storage Blob Data Contributor to the Managed
   Identity on the Storage Account. This lets the job read and write blobs using
   its identity instead of keys.

3. `deployer-roles.bicep` grants AcrPush and Storage Blob Data Contributor to the
   signed-in user (you). This lets you push images to ACR during deployment and
   manage blobs during development.

These modules are conditional because RBAC assignment requires Owner or User Access
Administrator permissions, which not all users have.

## Why RBAC Is Separate

In many enterprise environments, the person provisioning infrastructure (the developer)
does not have permission to assign RBAC roles. Role assignments require elevated
permissions (Owner or User Access Administrator on the resource).

This project handles that separation in two ways:

1. The Bicep modules include RBAC assignments behind an `includeRbac` flag. When
   the deployer has sufficient permissions, everything happens in one
   `azd provision` call.

2. A separate `scripts/assign-rbac.sh` script (and a Bicep-based alternative at
   `infra/rbac/main.bicep`) lets a privileged user assign roles independently,
   after the infrastructure already exists.

The preflight check (`scripts/verify-rbac.sh`) helps coordinate: developers can
see whether roles are assigned and, if not, request that an admin run the assignment
script.

## Helper Scripts

Beyond the hooks, several scripts assist with day-to-day operations:

### scripts/deploy-job.sh

Replaces `azd deploy` for this project. Standard `azd deploy` with
`host: containerapp` tries to pull the image locally and push it, which is
impractical for multi-GB CUDA images. This script instead:

1. Builds the image remotely via ACR Tasks (calls `hooks/acr-build.sh`)
2. Deploys using `azd deploy job --from-package`, which sends the image reference
   directly without any local Docker involvement

### scripts/run-job.sh

Starts a Container Apps Job execution. Options:

* No flags: starts the job and returns immediately
* `--wait`: starts the job and polls until completion
* `--logs`: starts, waits, then fetches container logs

### scripts/assign-rbac.sh

Assigns AcrPull and Storage Blob Data Contributor roles to the Managed Identity.
Supports two modes:

* Default: uses `az role assignment create` CLI commands
* `--use-bicep`: deploys `infra/rbac/main.bicep` instead

### scripts/verify-rbac.sh

Checks whether the required RBAC roles are assigned. Returns exit code 0 if all
roles exist, 1 if any are missing. Used by the preprovision hook and as a standalone
diagnostic.

### scripts/configure-storage-keys.sh

A fallback for environments where RBAC cannot be assigned. Retrieves the storage
account key, builds a connection string, and configures it as a secret on the
Container Apps Job. The job then uses the connection string instead of Managed
Identity for storage access.

### scripts/hooks/acr-build.sh

Shared logic for building the container image using ACR Tasks. Reads ACR
coordinates from the `azd` environment, tags the image with the git SHA and
a timestamp for uniqueness, and runs `az acr build` to upload the build
context and build remotely.

## The Container Image

The job image (`src/job/Dockerfile`) is intentionally minimal:

* Based on `nvidia/cuda:12.6.3-runtime-ubuntu24.04`
* Adds only `python3` (standard library, no pip or frameworks)
* Runs `check-gpu.sh` as the entrypoint

The GPU check script validates nvidia-smi availability, CUDA library presence, and
runs a `cudaMalloc`/`cudaFree` smoke test using Python ctypes. This verifies
that the Container Apps GPU environment is functional without requiring heavy
ML frameworks.

## Storage Access Modes

The project supports two authentication modes for the job to access Azure Blob Storage:

### RBAC Mode (default)

The Managed Identity authenticates using `DefaultAzureCredential`. The container
receives `AZURE_CLIENT_ID` (the MI's client ID) and `AZURE_STORAGE_ACCOUNT_NAME`
as environment variables. Azure SDK clients use these to obtain tokens automatically.

### Key Mode (fallback)

When RBAC assignment is not possible, `scripts/configure-storage-keys.sh` retrieves
the storage account key and stores it as a Container Apps secret. The job receives it
via `AZURE_STORAGE_CONNECTION_STRING`. This mode bypasses RBAC entirely but requires
manual key rotation management.

Set `USE_STORAGE_KEYS=true` before provisioning to configure key mode from the start,
or run the configure script after provisioning to switch.

## End-to-End Flow

Putting it all together, here is what a complete first-time setup looks like:

```text
Developer                          Azure
────────                          ─────
azd init                          (creates local .azure/ environment)
azd env set AZURE_LOCATION ...    (saves config locally)
azd env set USE_GPU true          (saves config locally)
                                    │
azd provision ─────────────────────►│
  preprovision hook                 │
    ├─ detect deployer identity     │
    └─ check RBAC (warns)          │
                                    │
  Bicep deployment ────────────────►│ Creates:
                                    │   Resource Group
                                    │   Managed Identity
                                    │   Log Analytics
                                    │   Container Registry
                                    │   Storage Account (4 containers)
                                    │   Container Apps Environment
                                    │   Container Apps Job
                                    │   RBAC assignments (if permitted)
                                    │
  postprovision hook               │
    ├─ ACR Tasks build ───────────►│ Builds + stores image in ACR
    └─ Update job image ──────────►│ Points job at new image
                                    │
(privileged user)                   │
./scripts/assign-rbac.sh ─────────►│ Grants AcrPull + BlobContributor
                                    │
./scripts/run-job.sh --logs ──────►│ Starts job, waits, shows logs
```

## Quick Reference

| File | Purpose |
| ---- | ------- |
| `azure.yaml` | Project definition with hook configuration |
| `infra/main.bicep` | Orchestrator template, calls all modules |
| `infra/main.parameters.json` | Maps `azd` env values to Bicep parameters |
| `infra/abbreviations.json` | Short prefixes for resource naming |
| `infra/modules/*.bicep` | One module per Azure resource type |
| `infra/rbac/main.bicep` | Standalone RBAC deployment for privileged users |
| `scripts/hooks/preprovision.sh` | Captures deployer ID, checks RBAC |
| `scripts/hooks/postprovision.sh` | Builds image, updates job |
| `scripts/hooks/acr-build.sh` | Shared ACR Tasks build logic |
| `src/job/Dockerfile` | Minimal CUDA + Python container |
| `src/job/check-gpu.sh` | GPU environment validation script |

## Further Reading

* [Azure Developer CLI documentation](https://learn.microsoft.com/en-us/azure/developer/azure-developer-cli/)
* [Bicep language reference](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/)
* [Container Apps Jobs overview](https://learn.microsoft.com/en-us/azure/container-apps/jobs)
* [ACR Tasks (remote build)](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-tasks-overview)
* [Managed Identity overview](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/overview)
* [Azure RBAC built-in roles](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles)
