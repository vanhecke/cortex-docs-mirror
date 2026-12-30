# CaaS Workloads

Path: Cortex XSIAM Documentation > Protect your endpoints > Endpoint security > Endpoint protection > CaaS Workloads
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/protect-your-endpoints/endpoint-security/endpoint-protection/caas-workloads
Products: cortex-xsiam
Summary: Protect Container as a Service (CaaS) workloads with Cortex XSIAM endpoint security.
Deploy the Cortex XSIAM container-embedded agent on Container as a Service (CaaS) environments to extend runtime security and vulnerability scanning to containerized workloads. The container-embedded Cortex XDR agent provides malware prevention, exploit protection, vulnerability assessment, and altered binary execution restriction for containers running on managed container services.

The container-embedded agent is a purpose-built agent that you embed in your container image during the Docker build process. It runs as an entry point within your application container, so it doesn't require a separate container.

> **Note:** This feature requires a Cortex Cloud Runtime Security or Cortex XSIAM Premium license. Every 10 container-embedded agents consume a single Cortex Cloud Runtime Security license.

## Supported environments

Cortex XSIAM supports the following managed container services. For the requirements and limitations of each service, see [Prerequisites](#prerequisites).

* AWS ECS Fargate: containers using x86_64 and AArch64 architecture
* Azure Container Instances (ACI): containers using x86_64 architecture
* Azure Container Apps (ACA), including Container Apps jobs: containers using x86_64 architecture
* Google Cloud Run: containers using x86_64 architecture

## Prerequisites

Before you deploy the container-embedded agent, enable container registry image scanning for the registry that hosts your image. Drift detection and posture require it.

Then expand your environment to see its other prerequisites.

**AWS ECS Fargate**

- Requirements: Disk space: 1.5 GB
- Requirements: 1 CPU
- Requirements: Memory: 512 MB
- Limitations: Don't override `ENTRYPOINT` or `CMD` in the task definition (`entryPoint` and `command` in the container definition).
- Limitations: `ENTRYPOINT` cannot be run in exec format with the `CMD` shell command.
- Limitations: AArch64-based architecture does not support exploit protection mechanisms.

**Azure Container Instances (ACI)**

- Requirements: 1 CPU
- Requirements: Memory: 1.5 GB
- Requirements: System-assigned managed identity
- Requirements: User-assigned managed identity
- Requirements: `UAMI_CLIENT_ID_XDR`: User-assigned client ID
- Requirements: `SUB_ID_XDR`: Azure subscription ID
- Requirements: `RG_XDR`: Resource group
- Requirements: `ACI_NAME_XDR`: Container name
- Supported deployments: System-assigned managed identity
- Supported deployments: User-assigned managed identity
- Limitations: Container groups with more than one container, including sidecars and init containers, are not supported. Split sidecars into separate container groups.
- Limitations: Images referenced by tag only are not supported.
- Limitations: Containers that exit before the startup vulnerability scan finishes, such as short-lived run-once container groups, do not report vulnerabilities.

**Azure Container Apps (ACA)**

- Requirements: Cortex XDR agent version 9.4.0 or later (Linux CaaS installer) a) Container template: The revision or job template must contain exactly one container, with no sidecars or init containers. b) Image reference (digest pinning): When you configure the workload with the embedded image, set the full image FQDN with the digest included. For example, `.azurecr.io/:@` or `.azurecr.io/@`. c) Identity: Enable a System-Assigned Managed Identity on the container app or job. d) The identity must have the Reader role, for example, on the resource group that contains the container app or job. Allow 5 to 10 minutes for the role assignment to propagate. If the identity or the Reader role is missing, the agent status is **Partially Protected**. e) Network: Allow outbound HTTPS (port 443) from the workload to `management.azure.com` and to your Cortex tenant communication and upload URLs. Check your network security group (NSG), user-defined route (UDR), and Azure Firewall rules. f) Asset discovery: Onboard your Azure subscriptions in the Azure cloud connector.
- Supported deployments: Container App: Long-running apps (Managed Environment &gt; App &gt; Revision &gt; Replica)
- Supported deployments: Container Apps job: Batch jobs
- Limitations: Multi-container templates, sidecars, and init containers are not supported. Split sidecars into separate apps.
- Limitations: Images referenced by tag only are not supported.
- Limitations: User-Assigned Managed Identity is not supported.
- Limitations: Job executions with parallelism greater than 1 are not supported.
- Limitations: Windows CaaS installers are not supported.
- Limitations: Short-lived jobs and containers that scale to zero and exit before the startup scan finishes do not report vulnerabilities.
- Limitations: Workload assets can take up to 1 hour to appear in the inventory.

**Google Cloud Run**

- Requirements: 1 CPU
- Requirements: Memory: 1.5 GB
- Supported deployments: Service account permissions: The service account has `roles/run.viewer` (Cloud Run Viewer)
- Supported deployments: Cloud Run service: Container count (up to 2 containers per service)
- Supported deployments: Cloud Run job: Container count (up to 1 container per job)
- Limitations: Cloud Run services: instance-based billing only
- Limitations: Execution environment: second generation

## Create the Dockerfile with the API

For details, see [Create distributions](https://cortex-docs.paloaltonetworks.com/xsiam-api/cortex-platform/endpoint-management#post-public_api-v1-distributions-create) in the [Cortex XSIAM API reference guide](https://cortex-docs.paloaltonetworks.com/xsiam-api).

## Create the Dockerfile in the UI

1. In Cortex XSIAM, select **Inventory** → **Endpoints** → **Agent Installations**, and then select **Create installer** to open the wizard.
2. On the **Package** step, select **CaaS** as the **Package Type**, and then select **Next**.
3. On the **Parameters** step, select **Container Embedded** as the **Deployment Type**, define the other installer parameters, and then drop your Dockerfile into the upload area. Cortex XSIAM checks your Dockerfile against the [prerequisites](#prerequisites).
4. When the Dockerfile passes the check, select **Next**.
5. On the **Metadata** step, enter a unique **Name**, and optionally a **Description** and **Endpoint tags**, and then select **Create**.
6. Right-click the new agent installation instance, and then download the generated Dockerfile.

## Embed the agent in your container image

Rebuild your container image with the generated Dockerfile.

During the build, Docker fetches the agent binary from the Cortex repository and adds it to the image. After the build finishes, you can use the image in CaaS environments that meet the prerequisites.
