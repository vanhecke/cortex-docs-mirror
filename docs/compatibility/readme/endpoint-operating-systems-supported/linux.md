# Linux

Path: Cortex XDR Compatibility Matrix > Where can I install the Cortex XDR agent? > Endpoint operating systems supported > Linux
Source: https://cortex-docs.paloaltonetworks.com/compatibility-matrix/readme/endpoint-operating-systems-supported/linux
Products: cortex-xdr-agent, cortex-xdr
## Supported Linux operating systems

The following Linux operating systems support the Cortex XDR agent.

The Cortex XDR agent protects Linux servers, there are two methods for agent protection; a Kernel module and a user-mode (eBPF-based) approach. To help you choose the best deployment for your environment, see the feature differences between these two modes in the latest Cortex XDR agent Admin guide, [Cortex XDR agent for Linux](https://cortex-docs.paloaltonetworks.com/cortex-xdr-agent/9.4-cortex-xdr-agent-admin-guide/cortex-xdr-agent-for-linux).

Cloud Optimized agents run only in **User Mode** (eBPF based), with these Kernel versions:

* x86_64: 5.10 or later
* aarch64: 6.4 or later

For more information, see [Cloud Optimized agent for Linux](https://cortex-docs.paloaltonetworks.com/cortex-xdr-agent/9.4-cortex-xdr-agent-admin-guide/cortex-xdr-agent-for-linux/cloud-optimized-agent-for-linux).

For the latest Kernel modules support see [here](https://cortex-docs.paloaltonetworks.com/linux-kernel-versions).

> **Note:** ### Note
>
> **Note:** Cortex XDR agent 9.1 was the last agent release supporting Linux kernels below 3.10. To avoid service disruption, hosts running kernels below 3.10 must not be upgraded beyond the 9.1 agent line. Disable auto-upgrades for endpoint profiles managing those machines, and prevent manual upgrades of the hosts to agent versions later than 9.1

### Alibaba Cloud Linux

****
- Cortex XDR agent: 9.4
- : 9.3
- : 9.2
- : 9.1-CE
- : 9.1
- : 8.7-CE

**Alibaba Cloud Linux 3**
- Cortex XDR agent: ✓
- : ✓
- : ✓
- : ✓
- : ✓
- : —

### AlmaLinux

****
- Cortex XDR agent: 9.4
- : 9.3
- : 9.2
- : 9.1-CE
- : 9.1
- : 8.7-CE

**AlmaLinux 10**
- Cortex XDR agent: ✓
- : ✓
- : ✓
- : ✓
- : ✓
- : ✓

**AlmaLinux 9**
- Cortex XDR agent: ✓
- : ✓
- : ✓
- : ✓
- : ✓
- : ✓

**AlmaLinux 8**
- Cortex XDR agent: ✓
- : ✓
- : ✓
- : ✓
- : ✓
- : ✓

### Amazon Linux/Amazon Linux 2/Amazon Linux 2023

****
- Cortex XDR agent: 9.4
- : 9.3
- : 9.2
- : 9.1-CE
- : 9.1
- : 8.7-CE

**AMI 2018.03**
- Cortex XDR agent: ✓
- : ✓
- : ✓
- : ✓
- : ✓
- : ✓

**Amazon Linux 2 AMI**
- Cortex XDR agent: ✓
- : ✓
- : ✓
- : ✓
- : ✓
- : ✓

**Amazon Linux 2 AMI (aarch64)**
- Cortex XDR agent: ✓
- : ✓
- : ✓
- : ✓
- : ✓
- : ✓

**Amazon Linux 2023**
- Cortex XDR agent: ✓
- : ✓
- : ✓
- : ✓
- : ✓
- : ✓

**Amazon Linux 2023 (aarch64)**
- Cortex XDR agent: ✓
- : ✓
- : ✓
- : ✓
- : ✓
- : —

### Azure Linux

****
- Cortex XDR agent: 9.4
- : 9.3
- : 9.2
- : 9.1-CE
- : 9.1
- : 8.7-CE

**Azure Linux 4x86_64**
- Cortex XDR agent: 
- : 
- : 
- : 
- : 
- : 

**✓**
- Cortex XDR agent: —
- : —
- : —
- : —
- : —
- : 

**Azure Linux 4**
- Cortex XDR agent: 
- : 
- : 
- : 
- : 
- : 
aarch64
 | ✓                | —   | —   | —      | —   |        |

### Debian

****
- Cortex XDR agent: 9.4
- : 9.3
- : 9.2
- : 9.1-CE
- : 9.1
- : 8.7-CE

**Debian 13 (Trixie)**
- Cortex XDR agent: ✓
- : ✓
- : ✓
- : ✓
- : ✓
- : ✓

**Debian 12 (Bookworm)**
- Cortex XDR agent: ✓
- : ✓
- : ✓
- : ✓
- : ✓
- : ✓

**Debian 11 (Bullseye)**
- Cortex XDR agent: ✓
- : ✓
- : ✓
- : ✓
- : ✓
- : ✓

**Debian 10 (Buster)**
- Cortex XDR agent: ✓
- : ✓
- : ✓
- : ✓
- : ✓
- : ✓

**Debian 10 (Buster) aarch64**
- Cortex XDR agent: ✓
- : ✓
- : ✓
- : ✓
- : ✓
- : ✓

**Debian 9 (Stretch)**
- Cortex XDR agent: ✓
- : ✓
- : ✓
- : ✓
- : ✓
- : ✓

### CentOS

****
- Cortex XDR agent: 9.4
- : 9.3
- : 9.2
- : 9.1-CE
- : 9.1
- : 8.7-CE

**CentOS Stream 9**
- Cortex XDR agent: ✓
- : ✓
- : ✓
- : ✓
- : ✓
- : ✓

**CentOS Stream 8**
- Cortex XDR agent: ✓
- : ✓
- : ✓
- : ✓
- : ✓
- : ✓

**CentOS Stream 8 aarch64**
- Cortex XDR agent: ✓
- : ✓
- : ✓
- : ✓
- : ✓
- : ✓

**CentOS 8**
- Cortex XDR agent: ✓
- : ✓
- : ✓
- : ✓
- : ✓
- : ✓

**CentOS 8 aarch64**
- Cortex XDR agent: ✓
- : ✓
- : ✓
- : ✓
- : ✓
- : ✓

**CentOS 7.9 aarch64**
- Cortex XDR agent: ✓ User mode agent not supported
- : ✓ User mode agent not supported
- : ✓ User mode agent not supported
- : ✓ User mode agent not supported
- : ✓ User mode agent not supported
- : ✓ User mode agent not supported

**CentOS 7**
- Cortex XDR agent: ✓
- : ✓
- : ✓
- : ✓
- : ✓
- : ✓

**CentOS 6 (6.7 and above)**
- Cortex XDR agent: —
- : —
- : Async mode only
- : ✓
- : ✓
- : ✓

### Fedora Server

****
- Cortex XDR agent: 9.4
- : 9.3
- : 9.2
- : 9.1-CE
- : 9.1
- : 8.7-CE

**Fedora Server (USM only)**
- Cortex XDR agent: ✓
- : ✓
- : ✓
- : ✓
- : ✓
- : ✓

### openSUSE

****
- Cortex XDR agent: 9.4
- : 9.3
- : 9.2
- : 9.1-CE
- : 9.1
- : 8.7-CE

**openSUSE Leap 16.0 (UM only)**
- Cortex XDR agent: ✓
- : ✓
- : ✓
- : ✓
- : 
- : 
From content release 2280-36261
 | ✓
From content release 2280-36261
 | —                                              |
| openSUSE Leap 15.6 (UM only) | ✓                | ✓   | ✓   | ✓
From content release 2160-30885
 | ✓
From content release 2160-30885
 | ✓
From content release 2160-30885
 |
| openSUSE Leap 15.3           | ✓                | ✓   | ✓   | ✓                                              | ✓                                              | ✓                                              |
| openSUSE Leap 15.2           | ✓                | ✓   | ✓   | ✓                                              | ✓                                              | ✓                                              |
| openSUSE Leap 15.1           | ✓                | ✓   | ✓   | ✓                                              | ✓                                              | ✓                                              |

### Oracle Linux

- : 9.4 — 9.3 — 9.2 — 9.1-CE — 9.1 — 8.7-CE
- Oracle 10 x86_64: ✓ — ✓ — ✓ — ✓ — ✓ — ✓ From content release 1940-22526
- Oracle 10 aarch64: ✓ — ✓ — ✓ — ✓ — ✓ — ✓ From content release 1940-22526
- Oracle 9 x86_64: ✓ — ✓ — ✓ — ✓ — ✓ — ✓
- Oracle 9 aarch64: ✓ — ✓ — ✓ — ✓ — ✓ — ✓
- Oracle 8 x86_64: ✓ — ✓ — ✓ — ✓ — ✓ — ✓
- Oracle 8 aarch64: ✓ — ✓ — ✓ — ✓ — ✓ — ✓
- Oracle 7: ✓ — ✓ — ✓ — ✓ — ✓ — ✓
- RHCK (kernel 2.6.32); UEK Release 2 (kernel 2.6.39); UEK Release 3 (kernel 3.8.13): RHCK (kernel 2.6.32)
- RHCK (kernel 2.6.32); UEK Release 2 (kernel 2.6.39); UEK Release 3 (kernel 3.8.13): UEK Release 2 (kernel 2.6.39)
- RHCK (kernel 2.6.32); UEK Release 2 (kernel 2.6.39); UEK Release 3 (kernel 3.8.13): UEK Release 3 (kernel 3.8.13)

### Red Hat Enterprise Linux

****
- Cortex XDR agent: 9.4
- : 9.3
- : 9.2
- : 9.1-CE
- : 9.1
- : 8.7-CE

**RHEL 10 x86_64**
- Cortex XDR agent: ✓
- : ✓
- : ✓
- : ✓
- : ✓
- : ✓

**RHEL 10 aarch64**
- Cortex XDR agent: ✓
- : ✓
- : ✓
- : ✓
- : ✓
- : ✓

**RHEL 9* x86_64**
- Cortex XDR agent: ✓
- : ✓
- : ✓
- : ✓
- : ✓
- : ✓

**RHEL 9* aarch64**
- Cortex XDR agent: ✓
- : ✓
- : ✓
- : ✓
- : ✓
- : ✓

**RHEL 8 x86_64**
- Cortex XDR agent: ✓
- : ✓
- : ✓
- : ✓
- : ✓
- : ✓

**RHEL 8 aarch64**
- Cortex XDR agent: User mode agent not supported
- : ✓ User mode agent not supported
- : ✓ User mode agent not supported
- : ✓ User mode agent not supported
- : ✓ User mode agent not supported
- : ✓ User mode agent not supported

**RHEL 7**
- Cortex XDR agent: ✓
- : ✓
- : ✓
- : ✓
- : ✓
- : ✓

**RHEL 6 (supports 6.7 and above)**
- Cortex XDR agent: —
- : —
- : Async mode only
- : ✓
- : ✓
- : ✓

> **Note:** ### \*RHEL 9 requirement
>
> **Note:** RHEL 9.3 and later requires Cortex XDR agent version 8.2 or later.

### Rocky Linux

****
- Cortex XDR agent: 9.4
- : 9.3
- : 9.2
- : 9.1-CE
- : 9.1
- : 8.7-CE

**Rocky Linux 10 x86_64**
- Cortex XDR agent: ✓
- : ✓
- : ✓
- : ✓
- : ✓
- : ✓

**Rocky Linux 9 x86_64**
- Cortex XDR agent: ✓
- : ✓
- : ✓
- : ✓
- : ✓
- : ✓

**Rocky Linux 9 aarch64**
- Cortex XDR agent: ✓
- : ✓
- : ✓
- : ✓
- : ✓
- : ✓

**Rocky Linux 8 x86_64**
- Cortex XDR agent: ✓
- : ✓
- : ✓
- : ✓
- : ✓
- : ✓

### SUSE Linux Enterprise Server

****
- Cortex XDR agent: 9.4
- : 9.3
- : 9.2
- : 9.1-CE
- : 9.1
- : 8.7-CE

**Server 16.0**
- Cortex XDR agent: ✓
- : ✓
- : ✓
- : ✓
- : 
- : 
From content release 2280-36261
 | ✓
From content release 2280-36261
 | —                                              |
| Server 15 SP7     | ✓                | ✓   | ✓               | ✓                                              | ✓                                              | ✓
From content release 1940-22526
 |
| Server 15 SP0-SP6 | ✓                | ✓   | ✓               | ✓                                              | ✓                                              | ✓                                              |
| Server 12 SP4-SP5 | ✓                | ✓   | ✓               | ✓                                              | ✓                                              | ✓                                              |
| Server 11 SP4     | —                | —   | Async mode only | ✓                                              | ✓                                              | ✓                                              |

### Ubuntu

****
- Cortex XDR agent: 9.4
- : 9.3
- : 9.2
- : 9.1-CE
- : 9.1
- : 8.7-CE

**26.04 LTS x86_64**
- Cortex XDR agent: ✓
- : ✓
- : ✓
- : ✓
- : ✓
- : —

**26.04 LTS aarch64**
- Cortex XDR agent: ✓
- : ✓
- : ✓
- : ✓
- : ✓
- : —

**24.04 LTS x86_64**
- Cortex XDR agent: ✓
- : ✓
- : ✓
- : ✓
- : ✓
- : ✓

**24.04 LTS aarch64**
- Cortex XDR agent: ✓
- : ✓
- : ✓
- : ✓
- : ✓
- : ✓

**22.04 LTS x86_64**
- Cortex XDR agent: ✓
- : ✓
- : ✓
- : ✓
- : ✓
- : ✓

**22.04 LTS aarch64**
- Cortex XDR agent: ✓
- : ✓
- : ✓
- : ✓
- : ✓
- : ✓

**20.04 LTS**
- Cortex XDR agent: ✓
- : ✓
- : ✓
- : ✓
- : ✓
- : ✓

**20.04 LTS aarch64**
- Cortex XDR agent: ✓
- : ✓
- : ✓
- : ✓
- : ✓
- : ✓

**18.04 LTS**
- Cortex XDR agent: ✓
- : ✓
- : ✓
- : ✓
- : ✓
- : ✓

**18.04 LTS aarch64**
- Cortex XDR agent: ✓
- : ✓
- : ✓
- : ✓
- : ✓
- : ✓

**16.04 LTS**
- Cortex XDR agent: ✓
- : ✓
- : ✓
- : ✓
- : ✓
- : ✓

**14.04 LTS**
- Cortex XDR agent: Async mode only
- : Async mode only
- : Async mode only
- : ✓
- : ✓
- : ✓

**12.04 LTS**
- Cortex XDR agent: Async mode only
- : Async mode only
- : Async mode only
- : ✓
- : ✓
- : ✓
