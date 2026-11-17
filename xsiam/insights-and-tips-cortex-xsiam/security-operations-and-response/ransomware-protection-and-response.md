---
description: >-
  Learn how Cortex XSIAM prevents, contains, investigates, and recovers from
  ransomware across every attack stage.
tags:
  - cortex-xsiam
---

# Ransomware protection and response

Cortex XSIAM stops ransomware in layers, so an attack that gets past one layer is caught by the next.

| Stage                        | Capability                                                                                                                                |
| ---------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| Before execution             | Local analysis (machine learning) and WildFire verdicts block known and unknown ransomware binaries.                                      |
| Initial access and execution | Exploit protection, behavioral threat protection, and child process protection stop exploits, malicious macros, and script-based loaders. |
| Encryption                   | The anti-ransomware module detects and halts encryption-like behavior.                                                                    |
| Spread                       | Isolate the endpoint manually, or automatically from a playbook, to stop lateral movement.                                                |
| Investigation                | The causality chain and case timeline show the root cause and every affected asset.                                                       |
| Recovery                     | Restore quarantined files, run remediation, and verify with a malware scan.                                                               |

See [How the Cortex XDR agent detects and prevents threats](../endpoint-and-agent-management/cortex-xdr-agent-detection-techniques), [Contain endpoints and investigate them live](../endpoint-and-agent-management/endpoint-isolation-and-live-terminal), and [Remediate and recover after an incident](remediation-actions).
