# Engine requirements
> Review Cortex engine hardware, operating system, network, and required URLs.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
src: cortex-xsiam/configure-cortex-xsiam/engines/engine-requirements, cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/engines/engine-requirements, cortex-cloud-posture-management/cases-and-issues/investigation-and-response/automation/engines/engine-requirements, cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/automation/engines/engine-requirements, cortex-agentix/configure-cortex-agentix/engines/engine-requirements

You can install engines on all Linux environments. Docker/Podman needs to be installed before installing an engine. If you are using the shell installer for an engine, Docker/Podman is installed automatically.

**Note:**
The Cron package is required to install engines on a Linux machine.

### **Engine hardware requirements**

If your hard drive is partitioned, we recommend a minimum of 50 GB for the `/var` partition.

| Component | Dev Environment Minimum | Production Minimum |
|---|---|---|
| CPU | 8 CPU cores | 16 CPU cores |
| CPU architecture | x86\_64 only | x86\_64 only |
| Memory | 16 GB RAM | 32 GB RAM |
| Storage | 100 GB | 100 GB |

### **Operating system requirements**

You can deploy a Cortex engine on the following operating systems:

| Operating System | Supported Versions |
|---|---|
| Ubuntu | 18.04, 20.04, 22.04, 24.04, 26.x |
| RHEL | 8.2 and later, 9.x, 10.x
Includes all minor versions of 9.x and 10.x.
|
| Oracle Linux | 7.x, 8.9, 9.3, 9.4, 10.1 |
| Amazon Linux | 2, Amazon Linux 2023 |
| Rocky Linux | 9.5, 9.6 |

**Note:**
CentOS 8.x reached End of Life (EOL) on December 31, 2021, and is no longer supported as an operating system.

CentOS 7.x reached End of Life (EOL) on June 30, 2024, and is no longer supported as an operating system.

### **Engine required URLs**

You need to allow the following in the URLs for Cortex engines to operate properly. The URLs are needed to pull container images from public Docker registries.

[only XSIAM XDR CLOUD-PM CLOUD-RT]

The endpoint URL is: `wss://api-<tenant domain>.xdr.<region>.paloaltonetworks.com/xsoar/d1ws`. For example, `wss://api-my-tenant.xdr.us.paloaltonetworks.com/xsoar/d1ws`

[/only]

[only AGENTIX]

The endpoint URL is: `wss://api-<tenant domain>.xdr.<region>.paloaltonetworks.com/xsoar/d1ws`.

[/only]

**Note:**
If you have configured a range of **Approved IP Ranges** under **Allowed Sessions** on the **Security Settings** page, the engine must communicate through one of the approved IPs.

| FUNCTION | SERVICE | PORT | DIRECTION |
|---|---|---|---|
| Integrations | | Integration-specific ports | Outbound |
| Engine connectivity | HTTPS | 443 (configurable) | Outbound |
| Docker |

- https://registry-1.docker.io

- https://registry.fedoraproject.org

- https://registry.access.redhat.com

- https://docker.io

- https://registry.docker.io

- https://auth.docker.io
This URL may change at Docker’s discretion.

- https://production.cloudflare.docker.com
This URL may change at Docker’s discretion.

| 443 | Outbound |
