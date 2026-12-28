---
description: >-
  Learn how the Cortex XDR agent in Cortex Cloud detects and prevents malware,
  exploits, ransomware, fileless attacks, and credential theft.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# Cortex XDR agent detection techniques

The Cortex XDR agent is a native endpoint protection platform (EPP) and EDR agent. It doesn't rely on a single technique. It combines several layers of signature, machine-learning, behavioral, and technique-based protection so it can stop known and unknown threats before and during execution. A separate antivirus product is not required.

### Detection and prevention layers

| Layer                           | Technique                                                                         | What it stops                                                                            |
| ------------------------------- | --------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| Threat intelligence             | Hash verdicts from WildFire and your allow and block lists                        | Known-malicious and known-good files                                                     |
| Local analysis                  | Static analysis with machine learning and pattern-matching rules, on the endpoint | Unknown malware before it runs, including when the endpoint is offline                   |
| WildFire                        | Cloud sandbox analysis of unknown files                                           | Zero-day malware. Verdict changes are pushed back to endpoints.                          |
| Behavioral threat protection    | Monitors causality chains of processes, files, registry, and network activity     | Living-off-the-land and fileless attacks, script and macro abuse, and multi-step attacks |
| Exploit protection              | Blocks exploitation _techniques_ in protected processes, not specific CVEs        | Memory-corruption and logic-flaw exploits, including against unpatched software          |
| Anti-ransomware                 | Monitors and halts encryption-like behavior                                       | Ransomware before data loss                                                              |
| Credential-gathering protection | Blocks attempts to access credential stores                                       | Credential theft tools                                                                   |
| Child process protection        | Blocks targeted processes from launching commonly abused child processes          | For example, an Office macro launching a script interpreter                              |

Which modules are available depends on the operating system and the security profiles you assign. For the full list per platform, see [Endpoint protection capabilities](https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/endpoint-security/endpoint-protection/endpoint-protection-capabilities) and [Endpoint protection modules](https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/endpoint-security/endpoint-protection/endpoint-protection-modules).

### Fileless and memory-based attacks

Fileless and in-memory attacks are handled by several layers working together:

* **Behavioral threat protection** detects malicious sequences of activity, regardless of whether a file is written to disk.
* **Malware protection for scripts and macros** examines PowerShell, JScript, VBScript, and Office macros on Windows.
* **Exploit protection** includes in-process shellcode protection on Windows and memory protection modules on Linux.

### Ransomware

The agent blocks ransomware in layers. Local analysis and WildFire stop known and unknown ransomware binaries before they run. Behavioral threat protection and the anti-ransomware module stop encryption activity that starts at runtime. In Cortex Cloud, you can then contain the endpoint with [endpoint isolation](https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/response-actions/isolate-an-endpoint).

### On-demand and periodic scans

The agent prevents threats at execution time, so a scheduled full-disk scan is not required for protection. To find dormant malware, enable a **Periodic Scan** (weekly or monthly) in the malware security profile, or [scan an endpoint on demand](https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/investigate-endpoints/scan-an-endpoint-for-malware).

See also [File analysis and protection flow](https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/endpoint-security/endpoint-protection/file-analysis-and-protection-flow).
