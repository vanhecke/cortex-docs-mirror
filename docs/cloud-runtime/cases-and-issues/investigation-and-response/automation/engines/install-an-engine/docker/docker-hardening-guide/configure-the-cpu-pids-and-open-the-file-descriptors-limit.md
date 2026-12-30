# Configure the CPU, PIDs, and open the file descriptors limit

Path: Cortex Cloud Runtime Security > Cases and issues > Investigation and response > Automation > Engines > Install an engine > Docker > Docker hardening guide > Configure the CPU, PIDs, and open the file descriptors limit
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/automation/engines/install-an-engine/docker/docker-hardening-guide/configure-the-cpu-pids-and-open-the-file-descriptors-limit
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/cases-and-issues/investigation-and-response/automation/engines/install-an-engine/docker/docker-hardening-guide/configure-the-cpu-pids-and-open-the-file-descriptors-limit
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/engines/install-an-engine/docker/docker-hardening-guide/configure-the-cpu-pids-and-open-the-file-descriptors-limit
Applies to: Cortex Cloud, Cortex XDR
Products: cortex-cloud, cortex-cloud-runtime

Set the advanced parameters to configure the CPU limit, PIDs limit, and the open file descriptor limit.

1. Edit the engine configuration file either by editing the `d1.conf` file, or If you installed via Shell, you can edit the configuration in the UI as well as editing the file directly. For details, see [Configure engines](../../../configure-engines.md).
2.  Add the following keys:

| Parameter | Key |
| --- | --- |
| Available CPU limit | **`"limit.docker.cpu": true, "docker.cpu.limit": "`**_**`<CPU Limit>`**_**`"`** We recommend to limit each container to 1 CPU. (For example, **`1.0`**. Default is 1.0). |
| PIDs limit | **`"python.pass.extra.keys": "--pids-limit=256"`** |
| Open file descriptors limit | **`"python.pass.extra.keys": "--ulimit=nofile=1024:8192"`** |
3. Save the changes.
4.  Restart the demisto service on the engine machine.

    **`sudo systemctl restart d1`**
