# CaaS Workloads
> Protect Container as a Service (CaaS) workloads with Cortex endpoint security.
Applies to: XSIAM XDR CLOUD-RT
src: cortex-xsiam/protect-your-endpoints/endpoint-security/endpoint-protection/caas-workloads, cortex-xdr/protect-your-endpoints/endpoint-protection/caas-workloads, cortex-cloud-runtime-security/endpoint-security/endpoint-protection/caas-workloads

Deploy the Cortex container-embedded agent on Container as a Service (CaaS) environments to extend runtime security and vulnerability scanning to containerized workloads. The container-embedded Cortex XDR agent provides malware prevention, exploit protection, vulnerability assessment, and altered binary execution restriction for containers running on managed container services.

The container-embedded agent is a purpose-built agent that you embed in your container image during the Docker build process. It runs as an entry point within your application container, so it doesn't require a separate container.

[only XSIAM]

**Note:**
This feature requires a Cortex Cloud Runtime Security or Cortex XSIAM Premium license. Every 10 container-embedded agents consume a single Cortex Cloud Runtime Security license.

[/only]

[only XDR CLOUD-RT]

**Note:**
This feature requires the Cortex add-on. Every 10 container-embedded agents consume a single Cortex license.

[/only]

## Supported environments

Cortex supports the following managed container services. For the requirements and limitations of each service, see Prerequisites.

* AWS ECS Fargate: containers using x86\_64 and AArch64 architecture
* Azure Container Instances (ACI): containers using x86\_64 architecture
* Azure Container Apps (ACA), including Container Apps jobs: containers using x86\_64 architecture
* Google Cloud Run: containers using x86\_64 architecture

## Prerequisites

Before you deploy the container-embedded agent, enable container registry image scanning for the registry that hosts your image. Drift detection and posture require it.

Then expand your environment to see its other prerequisites.

**AWS ECS Fargate**

| Prerequisite | Details |
|---|---|
| Requirements | Cortex XDR agent version 9.2.0 or later a) Resources per container: Disk space: 1.5 GB; 1 CPU; Memory: 512 MB b) Task definition requirement: Add the `SYS_PTRACE` Linux capability to the container definition (`linuxParameters` > `capabilities` > `add`). c) Asset discovery: Onboard your AWS environments. |
| Limitations | Don't override `ENTRYPOINT` or `CMD` in the task definition (`entryPoint` and `command` in the container definition).; `ENTRYPOINT` cannot be run in exec format with the `CMD` shell command.; AArch64-based architecture does not support exploit protection mechanisms. |

**Azure Container Instances (ACI)**

| Prerequisite | Details |
|---|---|
| Requirements | Cortex XDR agent version 9.3.0 or later **Workload rules** a) Container group: The container group must contain exactly one container, with no sidecars or init containers. b) Image reference (digest pinning): When you configure the workload with the embedded image, set the full image FQDN with the digest included. For example, `&#x3C;registry>.azurecr.io/&#x3C;repository>:&#x3C;tag>@&#x3C;digest>` or `&#x3C;registry>.azurecr.io/&#x3C;repository>@&#x3C;digest>`. **YAML deployment file settings** c) Resources per container: 1 CPU; Memory: 1.5 GB d) Identity: Define one of the following managed identities: System-assigned managed identity; User-assigned managed identity e) `securityContext: privileged: true` f) For a user-assigned managed identity, define the following environment variables: `UAMI_CLIENT_ID_XDR`: User-assigned client ID; `SUB_ID_XDR`: Azure subscription ID; `RG_XDR`: Resource group; `ACI_NAME_XDR`: Container name **Azure role assignment** g) Assign the Reader role to the identity on the container group. |
| Supported deployments | System-assigned managed identity; User-assigned managed identity |
| Limitations | Container groups with more than one container, including sidecars and init containers, are not supported. Split sidecars into separate container groups.; Images referenced by tag only are not supported.; Containers that exit before the startup vulnerability scan finishes, such as short-lived run-once container groups, do not report vulnerabilities. |

**Azure Container Apps (ACA)**

| Prerequisite | Details |
|---|---|
| Requirements | Cortex XDR agent version 9.4.0 or later (Linux CaaS installer) a) Container template: The revision or job template must contain exactly one container, with no sidecars or init containers. b) Image reference (digest pinning): When you configure the workload with the embedded image, set the full image FQDN with the digest included. For example, `&#x3C;registry>.azurecr.io/&#x3C;repository>:&#x3C;tag>@&#x3C;digest>` or `&#x3C;registry>.azurecr.io/&#x3C;repository>@&#x3C;digest>`. c) Identity: Enable a System-Assigned Managed Identity on the container app or job. d) The identity must have the Reader role, for example, on the resource group that contains the container app or job. Allow 5 to 10 minutes for the role assignment to propagate. If the identity or the Reader role is missing, the agent status is **Partially Protected**. e) Network: Allow outbound HTTPS (port 443) from the workload to `management.azure.com` and to your Cortex tenant communication and upload URLs. Check your network security group (NSG), user-defined route (UDR), and Azure Firewall rules. f) Asset discovery: Onboard your Azure subscriptions in the Azure cloud connector. |
| Supported deployments | Container App: Long-running apps (Managed Environment > App > Revision > Replica); Container Apps job: Batch jobs |
| Limitations | Multi-container templates, sidecars, and init containers are not supported. Split sidecars into separate apps.; Images referenced by tag only are not supported.; User-Assigned Managed Identity is not supported.; Job executions with parallelism greater than 1 are not supported.; Windows CaaS installers are not supported.; Short-lived jobs and containers that scale to zero and exit before the startup scan finishes do not report vulnerabilities.; Workload assets can take up to 1 hour to appear in the inventory. |

**Google Cloud Run**

| Prerequisite | Details |
|---|---|
| Requirements | Cortex XDR agent version 9.3.0 or later a) Resources per container: 1 CPU; Memory: 1.5 GB b) Dockerfile requirement: For log retention, set the `XDR_LOG_DIR` environment variable to the log path, for example, `/opt/traps/log`. You can't use `/var/log` or any of its subfolders. c) Image reference (digest pinning): When you configure the workload with the embedded image, set the full image FQDN with the digest included. For example, `&#x3C;region>-docker.pkg.dev/&#x3C;project>/&#x3C;repository>/&#x3C;image>@&#x3C;digest>`. |
| Supported deployments | Service account permissions: The service account has `roles/run.viewer` (Cloud Run Viewer); Cloud Run service: Container count (up to 2 containers per service); Cloud Run job: Container count (up to 1 container per job) |
| Limitations | Cloud Run services: instance-based billing only; Execution environment: second generation |

## Create the Dockerfile with the API

[only XSIAM CLOUD-RT]

For details, see [Create distributions](../../../../api/cortex-platform/endpoint-management.md) in the Cortex API reference guide.

[/only]

[only XDR]

For details, see Create distributions in the Cortex XDR API reference guide.

[/only]

## Create the Dockerfile in the UI

1. In Cortex, select **Inventory** → **Endpoints** → **Agent Installations**, and then select **Create installer** to open the wizard.
2. On the **Package** step, select **CaaS** as the **Package Type**, and then select **Next**.
3. On the **Parameters** step, select **Container Embedded** as the **Deployment Type**, define the other installer parameters, and then drop your Dockerfile into the upload area. Cortex checks your Dockerfile against the prerequisites.
4. When the Dockerfile passes the check, select **Next**.
5. On the **Metadata** step, enter a unique **Name**, and optionally a **Description** and **Endpoint tags**, and then select **Create**.
6. Right-click the new agent installation instance, and then download the generated Dockerfile.

## Embed the agent in your container image

Rebuild your container image with the generated Dockerfile.

During the build, Docker fetches the agent binary from the Cortex repository and adds it to the image. After the build finishes, you can use the image in CaaS environments that meet the prerequisites.
