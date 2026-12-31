# Podman
> Install, configure, and troubleshoot Podman for Cortex engines.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
src: cortex-xsiam/configure-cortex-xsiam/engines/install-an-engine/podman, cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/engines/install-an-engine/podman, cortex-cloud-posture-management/cases-and-issues/investigation-and-response/automation/engines/install-an-engine/podman, cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/automation/engines/install-an-engine/podman, cortex-agentix/configure-cortex-agentix/engines/podman

[Podman](https://podman.io/) is a daemonless container engine for developing, managing, and running [OCI containers](https://opencontainers.org/) on Linux. Containers can run as root or in rootless mode.

The Shell installer detects the operating system’s container management type. On RHEL 8 and later, it installs and configures Podman for rootless mode.

**Note:**
Engine upgrades retain the existing container management type.

PowerShell integrations might require default SELinux policy configuration. Podman can affect processes that `mmap` to `/dev/zero`.

### Docker hardening guidelines

Docker hardening guidelines can be applied to Podman, except Limit Available Memory, Limit Available CPU, and Limit PIDS.
