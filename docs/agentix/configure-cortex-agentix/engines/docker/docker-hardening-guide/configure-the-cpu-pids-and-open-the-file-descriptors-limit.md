# Configure the CPU, PIDs, and open the file descriptors limit

Path: Cortex AgentiX Documentation > Configure Cortex AgentiX > Engines > Docker > Docker hardening guide > Configure the CPU, PIDs, and open the file descriptors limit
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/configure-cortex-agentix/engines/docker/docker-hardening-guide/configure-the-cpu-pids-and-open-the-file-descriptors-limit
Products: cortex-agentix
Summary: Configure CPU, PID, and file descriptor limits for Cortex AgentiX engine Docker containers.
Set the advanced parameters to configure the CPU limit, PIDs limit, and the open file descriptor limit.

1. Edit the engine configuration file either by editing the `d1.conf` file, or If you installed via Shell, you can edit the configuration in the UI as well as editing the file directly. For details, see [Configure engines](../../configure-engines.md).
2.  Add the following keys:

| Parameter | Key |
| --- | --- |
| Available CPU limit | `"limit.docker.cpu": true, "docker.cpu.limit": "`_`<CPU Limit>`_`"` We recommend to limit each container to 1 CPU. (For example, `1.0`. Default is 1.0). |
| PIDs limit | `"python.pass.extra.keys": "--pids-limit=256"` |
| Open file descriptors limit | `"python.pass.extra.keys": "--ulimit=nofile=1024:8192"` |
3. Save the changes.
4.  Restart the demisto service on the engine machine.

    `sudo systemctl restart d1`
