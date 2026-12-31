# Docker hardening guide
> Harden Docker hosts and containers to secure Cortex engine deployments.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
src: cortex-xsiam/configure-cortex-xsiam/engines/install-an-engine/docker/docker-hardening-guide, cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/engines/install-an-engine/docker/docker-hardening-guide, cortex-cloud-posture-management/cases-and-issues/investigation-and-response/automation/engines/install-an-engine/docker/docker-hardening-guide, cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/automation/engines/install-an-engine/docker/docker-hardening-guide, cortex-agentix/configure-cortex-agentix/engines/docker/docker-hardening-guide

The following describes the engine settings we recommend for securely running Docker containers.

When editing the configuration file, you can limit container resources, open file descriptors, limit available CPU, and more. For example, add the following keys to the configuration file:

[only XSIAM AGENTIX]

```json
{
  "docker.run.internal.asuser": true,
  "limit.docker.cpu": true,
  "limit.docker.memory": true,
  "python.pass.extra.keys": "--pids-limit=256##--ulimit=nofile=1024:8192"
}
```

[/only]

[only XDR CLOUD-PM CLOUD-RT]

`{"docker.run.internal.asuser": true,"limit.docker.cpu": true,"limit.docker.memory": true,"python.pass.extra.keys": "--pids-limit=256##--ulimit=nofile=1024:8192"}`

[/only]

[only XSIAM XDR CLOUD-PM CLOUD-RT]

**Note:**
We recommend reviewing _Docker network hardening_ below before changing any parameters in the configuration file.

[/only]

[only AGENTIX]

**Note:**
We recommend reviewing [Docker network hardening](docker-hardening-guide/docker-network-hardening.md) before changing any parameters in the configuration file.

[/only]

To securely run Docker containers, we recommend using the latest Docker version.

You can _Check Docker Hardening Configurations_ to verify that the Docker container has been hardened according to the settings we recommend.

[only XSIAM]

**Note:**
The settings below can also be applied to Podman, with the exception of limiting available memory, limiting available CPU, and limiting PIDS.

[/only]

[only XDR CLOUD-PM CLOUD-RT]

**Note:**
The settings below can also be applied to [Podman](../podman.md), with the exception of limiting available memory, limiting available CPU, and limiting PIDS.

[/only]

[only AGENTIX]

**Note:**
The settings in this section can also be applied to [Podman](../podman.md), with the exception of limiting available memory, limiting available CPU, and limiting PIDS.

[/only]
