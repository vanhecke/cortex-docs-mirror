---
description: >-
  Compare Cortex XDR agent Kernel Mode and User Space (eBPF) operation modes for
  Linux endpoints in Cortex XDR.
tags:
  - cortex-xdr
---

# Cortex XDR agent Linux operation modes

The Cortex XDR agent combines lightweight kernel-level visibility, user-space processing, and cloud analysis. Heavy analysis, such as WildFire sandboxing and analytics baselining, runs in the cloud, not on the endpoint.

On Linux, you choose how the Cortex XDR agent collects data and enforces protection.

|                                                                                               | Kernel Mode                                                                                              | User Space (eBPF)                                           |
| --------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------- |
| How it works                                                                                  | Loads a kernel module compatible with the endpoint kernel                                                | Uses eBPF; no Cortex kernel module is loaded                |
| Exploit and malware protection, EDR data collection                                           | Yes                                                                                                      | Yes                                                         |
| Kernel integrity monitoring, kernel module examination, local privilege escalation protection | Yes                                                                                                      | No                                                          |
| Requirements                                                                                  | Supported kernel module for your distribution. With UEFI Secure Boot, enroll the Cortex XDR certificate. | Cortex XDR agent 7.7 or later and Linux kernel 5.0 or later |

To use eBPF, set **Agent Operation Mode** to **User Space** in the Linux Agent Settings profile. You can also configure Kernel Mode Cortex XDR agents to fall back to User Space when a compatible kernel module isn't available. If neither mode's requirements are met, the Cortex XDR agent runs in asynchronous mode.

For hardware and package requirements, see the Linux requirements in the [Cortex XDR agent documentation](https://cortex-docs.paloaltonetworks.com/cortex-xdr-agent-docs/readme).
