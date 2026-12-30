# Podman

Path: Cortex Cloud Runtime Security > Cases and issues > Investigation and response > Automation > Engines > Install an engine > Podman
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/automation/engines/install-an-engine/podman
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/cases-and-issues/investigation-and-response/automation/engines/install-an-engine/podman
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/engines/install-an-engine/podman
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/configure-cortex-agentix/engines/podman
Applies to: Cortex Cloud, Cortex XDR, Cortex AgentiX
Products: cortex-cloud, cortex-cloud-runtime
Summary: Install, configure, and troubleshoot Podman for Cortex Cloud engines.

[Podman](https://podman.io/) is a daemonless container engine for developing, managing, and running [OCI containers](https://opencontainers.org/) on Linux. Containers can run as root or in rootless mode.

The Shell installer detects the operating system’s container management type. On RHEL 8 and later, it installs and configures Podman for rootless mode.

> **Note:** Engine upgrades retain the existing container management type.

PowerShell integrations might require default SELinux policy configuration. Podman can affect processes that `mmap` to `/dev/zero`.

#### Docker hardening guidelines

Docker hardening guidelines can be applied to Podman, except Limit Available Memory, Limit Available CPU, and Limit PIDS.
