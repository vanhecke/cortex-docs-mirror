# Troubleshooting Resources for Linux

Path: Cortex XDR Agent Administrator Guide > Cortex XDR Agent for Linux > Troubleshooting Resources for Linux
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr-agent/9.4-cortex-xdr-agent-admin-guide/cortex-xdr-agent-for-linux/troubleshooting-resources-for-linux
Products: cortex-xdr-agent, cortex-xdr-agent-9.4
Summary: Refer to the following troubleshooting resources for the Cortex XDR agent for Linux.
- Resource: Description
- Services and Processes: `/opt/traps/bin/pmd`‑ Running with root privileges.
- Services and Processes: `/opt/traps/bin/dypd` or `/opt/traps/bin/dypdng` (depending on the Linux kernel version) - Running with root privileges, `pmd` starts and stops a single `dypd` helper process.
- Services and Processes: `/opt/traps/analyzerd/clad`- Unprivileged process running inside the sandbox, `pmd` starts and stops a single `analyzerd` helper process.
- Services and Processes: `/opt/traps/analyzerd/spmd`‑ Unprivileged process running inside the sandbox, `pmd` starts and stops a single `analyzerd` helper process.
- Services and Processes: `/opt/traps/python/payload/lted`‑ Unprivileged process running inside the sandbox, `pmd` starts and stops multiple `lted` processes on demand.
- Services and Processes: `/opt/traps/python/payload/pyxd`
- Memory usage of lted processes: All `lted` instances are forks of the same process, sharing most of the physical memory pages. Using `ps` and sum of RSS of all `lted` instances could be misleading, since the same shared memory pages will be counted several times. The correct way to analyze memory usage of `lted` processes is using PSS (Proportional set size), which can be calculated by the `smem` utility.
- Cortex XDR agent logs: Installation logs: `/var/log/traps-install.log`
- Cortex XDR agent logs: Agent logs: `/var/log/traps/`
- Kernel Module: /lib/modules/$&lt;**uname -r**&gt;/traps/traps.ko
