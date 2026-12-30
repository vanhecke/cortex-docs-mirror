# Docker hardening guide

Path: Cortex AgentiX Documentation > Configure Cortex AgentiX > Engines > Docker > Docker hardening guide
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/configure-cortex-agentix/engines/docker/docker-hardening-guide
Products: cortex-agentix
Summary: Harden Docker deployments that support Cortex AgentiX engines with security configuration guidance.
The following describes the engine settings we recommend for securely running Docker containers.

When editing the configuration file, you can limit container resources, open file descriptors, limit available CPU, and more. For example, add the following keys to the configuration file:

```json
{
  "docker.run.internal.asuser": true,
  "limit.docker.cpu": true,
  "limit.docker.memory": true,
  "python.pass.extra.keys": "--pids-limit=256##--ulimit=nofile=1024:8192"
}
```

> **Note:** We recommend reviewing [Docker network hardening](docker-hardening-guide/docker-network-hardening.md) before changing any parameters in the configuration file.

To securely run Docker containers, we recommend using the latest Docker version.

You can _Check Docker Hardening Configurations_ to verify that the Docker container has been hardened according to the settings we recommend.

> **Note:** The settings in this section can also be applied to [Podman](../podman.md), with the exception of limiting available memory, limiting available CPU, and limiting PIDS.
