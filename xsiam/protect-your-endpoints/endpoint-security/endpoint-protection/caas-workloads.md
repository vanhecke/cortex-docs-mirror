---
description: >-
  Protect Container as a Service (CaaS) workloads with Cortex XSIAM endpoint
  security.
tags:
  - cortex-xsiam
---

# CaaS Workloads

Deploy the Cortex XSIAM container-embedded agent on Container as a Service (CaaS) environments to extend runtime security and vulnerability scanning to containerized workloads. The container-embedded Cortex XDR agent provides malware prevention, exploit protection, vulnerability assessment, and altered binary execution restriction for containers running on managed container services.

The container-embedded agent is a purpose-built agent that you embed in your container image during the Docker build process. It runs as an entry point within your application container, so it doesn't require a separate container.

{% hint style="info" %}
This feature requires a Cortex Cloud Runtime Security or Cortex XSIAM Premium license. Every 10 container-embedded agents consume a single Cortex Cloud Runtime Security license.
{% endhint %}

## Supported environments

Cortex XSIAM supports the following managed container services. For the requirements and limitations of each service, see [Prerequisites](#prerequisites).

* AWS ECS Fargate: containers using x86\_64 and AArch64 architecture
* Azure Container Instances (ACI): containers using x86\_64 architecture
* Azure Container Apps (ACA), including Container Apps jobs: containers using x86\_64 architecture
* Google Cloud Run: containers using x86\_64 architecture

## Prerequisites

Before you deploy the container-embedded agent, enable container registry image scanning for the registry that hosts your image. Drift detection and posture require it.

Then expand your environment to see its other prerequisites.

<details>

<summary>AWS ECS Fargate</summary>

<table><thead><tr><th width="250.25">Prerequisite</th><th>Details</th></tr></thead><tbody><tr><td>Requirements</td><td><p>Cortex XDR agent version 9.2.0 or later</p><p>a) Resources per container:</p><ul><li>Disk space: 1.5 GB</li><li>1 CPU</li><li>Memory: 512 MB</li></ul><p>b) Task definition requirement: Add the <code>SYS_PTRACE</code> Linux capability to the container definition (<code>linuxParameters</code> > <code>capabilities</code> > <code>add</code>).</p><p>c) Asset discovery: Onboard your AWS environments.</p></td></tr><tr><td>Limitations</td><td><ul><li>Don't override <code>ENTRYPOINT</code> or <code>CMD</code> in the task definition (<code>entryPoint</code> and <code>command</code> in the container definition).</li><li><code>ENTRYPOINT</code> cannot be run in exec format with the <code>CMD</code> shell command.</li><li>AArch64-based architecture does not support exploit protection mechanisms.</li></ul></td></tr></tbody></table>

</details>

<details>

<summary>Azure Container Instances (ACI)</summary>

<table><thead><tr><th width="250.25">Prerequisite</th><th>Details</th></tr></thead><tbody><tr><td>Requirements</td><td><p>Cortex XDR agent version 9.3.0 or later</p><p><strong>Workload rules</strong></p><p>a) Container group: The container group must contain exactly one container, with no sidecars or init containers.</p><p>b) Image reference (digest pinning): When you configure the workload with the embedded image, set the full image FQDN with the digest included. For example, <code>&#x3C;registry>.azurecr.io/&#x3C;repository>:&#x3C;tag>@&#x3C;digest></code> or <code>&#x3C;registry>.azurecr.io/&#x3C;repository>@&#x3C;digest></code>.</p><p><strong>YAML deployment file settings</strong></p><p>c) Resources per container:</p><ul><li>1 CPU</li><li>Memory: 1.5 GB</li></ul><p>d) Identity: Define one of the following managed identities:</p><ul><li>System-assigned managed identity</li><li>User-assigned managed identity</li></ul><p>e) <code>securityContext: privileged: true</code></p><p>f) For a user-assigned managed identity, define the following environment variables:</p><ul><li><code>UAMI_CLIENT_ID_XDR</code>: User-assigned client ID</li><li><code>SUB_ID_XDR</code>: Azure subscription ID</li><li><code>RG_XDR</code>: Resource group</li><li><code>ACI_NAME_XDR</code>: Container name</li></ul><p><strong>Azure role assignment</strong></p><p>g) Assign the Reader role to the identity on the container group.</p></td></tr><tr><td>Supported deployments</td><td><ul><li>System-assigned managed identity</li><li>User-assigned managed identity</li></ul></td></tr><tr><td>Limitations</td><td><ul><li>Container groups with more than one container, including sidecars and init containers, are not supported. Split sidecars into separate container groups.</li><li>Images referenced by tag only are not supported.</li><li>Containers that exit before the startup vulnerability scan finishes, such as short-lived run-once container groups, do not report vulnerabilities.</li></ul></td></tr></tbody></table>

</details>

<details>

<summary>Azure Container Apps (ACA)</summary>

<table><thead><tr><th width="250.25">Prerequisite</th><th>Details</th></tr></thead><tbody><tr><td>Requirements</td><td><p>Cortex XDR agent version 9.4.0 or later (Linux CaaS installer)</p><p>a) Container template: The revision or job template must contain exactly one container, with no sidecars or init containers.</p><p>b) Image reference (digest pinning): When you configure the workload with the embedded image, set the full image FQDN with the digest included. For example, <code>&#x3C;registry>.azurecr.io/&#x3C;repository>:&#x3C;tag>@&#x3C;digest></code> or <code>&#x3C;registry>.azurecr.io/&#x3C;repository>@&#x3C;digest></code>.</p><p>c) Identity: Enable a System-Assigned Managed Identity on the container app or job.</p><p>d) The identity must have the Reader role, for example, on the resource group that contains the container app or job. Allow 5 to 10 minutes for the role assignment to propagate. If the identity or the Reader role is missing, the agent status is <strong>Partially Protected</strong>.</p><p>e) Network: Allow outbound HTTPS (port 443) from the workload to <code>management.azure.com</code> and to your Cortex tenant communication and upload URLs. Check your network security group (NSG), user-defined route (UDR), and Azure Firewall rules.</p><p>f) Asset discovery: Onboard your Azure subscriptions in the Azure cloud connector.</p></td></tr><tr><td>Supported deployments</td><td><ul><li>Container App: Long-running apps (Managed Environment > App > Revision > Replica)</li><li>Container Apps job: Batch jobs</li></ul></td></tr><tr><td>Limitations</td><td><ul><li>Multi-container templates, sidecars, and init containers are not supported. Split sidecars into separate apps.</li><li>Images referenced by tag only are not supported.</li><li>User-Assigned Managed Identity is not supported.</li><li>Job executions with parallelism greater than 1 are not supported.</li><li>Windows CaaS installers are not supported.</li><li>Short-lived jobs and containers that scale to zero and exit before the startup scan finishes do not report vulnerabilities.</li><li>Workload assets can take up to 1 hour to appear in the inventory.</li></ul></td></tr></tbody></table>

</details>

<details>

<summary>Google Cloud Run</summary>

<table><thead><tr><th width="250.25">Prerequisite</th><th>Details</th></tr></thead><tbody><tr><td>Requirements</td><td><p>Cortex XDR agent version 9.3.0 or later</p><p>a) Resources per container:</p><ul><li>1 CPU</li><li>Memory: 1.5 GB</li></ul><p>b) Dockerfile requirement: For log retention, set the <code>XDR_LOG_DIR</code> environment variable to the log path, for example, <code>/opt/traps/log</code>. You can't use <code>/var/log</code> or any of its subfolders.</p><p>c) Image reference (digest pinning): When you configure the workload with the embedded image, set the full image FQDN with the digest included. For example, <code>&#x3C;region>-docker.pkg.dev/&#x3C;project>/&#x3C;repository>/&#x3C;image>@&#x3C;digest></code>.</p></td></tr><tr><td>Supported deployments</td><td><ul><li>Service account permissions: The service account has <code>roles/run.viewer</code> (Cloud Run Viewer)</li><li>Cloud Run service: Container count (up to 2 containers per service)</li><li>Cloud Run job: Container count (up to 1 container per job)</li></ul></td></tr><tr><td>Limitations</td><td><ul><li>Cloud Run services: instance-based billing only</li><li>Execution environment: second generation</li></ul></td></tr></tbody></table>

</details>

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
