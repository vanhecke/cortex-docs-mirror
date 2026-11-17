---
description: Review XDR Collector requirements for Cortex XSIAM.
tags:
  - cortex-xsiam
---

# XDR Collector machine requirements and supported operating systems

You can configure XDR Collectors that are dedicated for on-premise data collection on Windows and Linux machines. The following hardware and software specifications are required for the collector machines.

### Linux

| Requirement       | Specifications                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Processor         | 2.3 GHz dual-core                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| RAM               | 4GB; 8GB recommended                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| Hard disk space   | 10GB                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| Architecture      | x86 64-bit                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| Kernel version    | 2.6.32                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| Software packages | <ul><li>Verify you have standard Unix programs installed.</li><li>ca-certificates</li><li>openssl 1.0.0 or a later release</li><li><p>Distributions with SELinux in enforcing or permissive mode:</p><ul><li>Red Hat Enterprise Linux 6 and Oracle Linux 6: policycoreutils-python</li><li>Red Hat Enterprise Linux 7 and Oracle Linux 7: policycoreutils-python and selinux-policy-devel</li><li>SUSE: policycoreutils-python and selinux-policy-devel</li><li>Debian and Ubuntu: policycoreutils and selinux-policy-dev</li></ul></li></ul> |
| Networking        | <ul><li>Allow communication from the XDR Collector TCP port to the server (the default is port 443).</li></ul>                                                                                                                                                                                                                                                                                                                                                                                                                                |

#### Supported operating system versions

| Operating system             | Version       |
| ---------------------------- | ------------- |
| Red Hat Enterprise Linux     | 10.0          |
| SUSE Linux Enterprise Server | 15 SP7        |
| Red Hat Enterprise Linux     | 9             |
| Red Hat Enterprise Linux     | 8             |
| Red Hat Enterprise Linux     | 7             |
| Red Hat Enterprise Linux     | 6.7 and later |
| SUSE Linux Enterprise Server | 15 SP6        |
| SUSE Linux Enterprise Server | 15 SP5        |
| SUSE Linux Enterprise Server | 15 SP4        |
| SUSE Linux Enterprise Server | 15 SP3        |
| SUSE Linux Enterprise Server | 15 SP2        |
| SUSE Linux Enterprise Server | 15 SP1        |
| SUSE Linux Enterprise Server | 15 SP0        |
| SUSE Linux Enterprise Server | 12            |
| Ubuntu Server                | 22            |
| Ubuntu Server                | 20            |
| Ubuntu Server                | 18            |
| Ubuntu Server                | 16            |
| Ubuntu Server                | 14            |
| Ubuntu Server                | 12            |
| Oracle Linux                 | 9             |
| Oracle Linux                 | 8             |
| Oracle Linux                 | 7             |
| Oracle Linux                 | 6.7 and later |

### Windows

| Requirement                | Specifications                                                                                                                                                                              |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Processor                  | <ul><li>Intel Pentium 4 or later with SSE2 instruction set support</li><li>AMD Opteron/Athlon 64 or later with SSE2 instruction set support</li><li>Dual core processor (minimum)</li></ul> |
| RAM                        | 2GB minimum                                                                                                                                                                                 |
| Hard disk space            | 200MB minimum; 20GB recommended                                                                                                                                                             |
| Networking                 | <ul><li>Allow communication from the XDR Collector TCP port to the server (the default is port 443).</li></ul>                                                                              |
| Applications and utilities | <ul><li>Windows Accessories (Notepad) to view logs</li></ul>                                                                                                                                |

#### Supported operating system versions

**XDR Collector (XDRC) version 1.5.0 and later**

| Operating system | Version                                                                                        |
| ---------------- | ---------------------------------------------------------------------------------------------- |
| Windows Server   | 2025                                                                                           |
| Windows Server   | 2022                                                                                           |
| Windows Server   | 2019 Standard (Server Core)                                                                    |
| Windows Server   | 2019                                                                                           |
| Windows Server   | 2016 Datacenter edition                                                                        |
| Windows Server   | 2016 (Standard edition; Server with Desktop experience, previously known as Server with a GUI) |
| Windows Server   | 2012 R2 (6.3.x), All editions; FIPS mode                                                       |
| Windows Server   | Core option (Windows Server 2012 R2 and 2016 only)                                             |
| Windows Server   | Datacenter                                                                                     |
| Windows 11       | Windows 11                                                                                     |
| Windows 11       | Updates 22H2, 22H1                                                                             |
| Windows 11       | Pro, Pro Education, Pro Workstations                                                           |
| Windows 11       | Enterprise                                                                                     |
| Windows 11       | Education, Home                                                                                |
| Windows 11       | IoT Enterprise                                                                                 |
| Windows 10       | Updates 22H2, 22H1                                                                             |
| Windows 10       | Updates 21H2, 21H1, 20H2, 2004, 1709, 1909, 1903, 1809, 1803 (Enterprise and Professional)     |
| Windows 10       | Enterprise 2019 LTSC                                                                           |
| Windows 10       | Enterprise (CB, CBB, and LTSB)                                                                 |
| Windows 10       | Pro (CB and CBB)                                                                               |
| Windows 10       | Education                                                                                      |
| Windows 10       | IoT Enterprise                                                                                 |
| Windows 10       | IoT Core                                                                                       |

**XDR Collector (XDRC) version 1.4.3 and later**

| Operating system | Version                                                      |
| ---------------- | ------------------------------------------------------------ |
| Windows Server   | Core option (Windows Server 2012 R2 only)                    |
| Windows Server   | 2012 (Supported until January 2026), All editions; FIPS mode |
| Windows 8        | 8.1 (and with FIPS mode)                                     |
| Windows 8        | Embedded 8.1 Professional (Supported until January 2023)     |
