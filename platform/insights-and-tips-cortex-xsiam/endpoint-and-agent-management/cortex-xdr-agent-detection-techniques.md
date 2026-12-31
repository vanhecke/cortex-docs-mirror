# Cortex XDR Agent detection techniques
> Learn how the Cortex XDR agent in Cortex detects and prevents malware, exploits, ransomware, fileless attacks, and credential theft.
Applies to: XSIAM XDR CLOUD-RT
src: cortex-xsiam/insights-and-tips-cortex-xsiam/endpoint-and-agent-management/cortex-xdr-agent-detection-techniques, cortex-xdr/insights-and-tips-cortex-xdr/endpoint-and-cortex-xdr-agent-management/cortex-xdr-agent-detection-techniques, cortex-cloud-runtime-security/insights-and-tips-cortex-cloud/endpoint-and-cortex-xdr-agent-management/cortex-xdr-agent-detection-techniques

The Cortex XDR agent is a native endpoint protection platform (EPP) and EDR agent. It doesn't rely on a single technique. It combines several layers of signature, machine-learning, behavioral, and technique-based protection so it can stop known and unknown threats before and during execution. A separate antivirus product is not required.

### Detection and prevention layers

| Layer | Technique | What it stops |
|---|---|---|
| Threat intelligence | Hash verdicts from WildFire and your allow and block lists | Known-malicious and known-good files |
| Local analysis | Static analysis with machine learning and pattern-matching rules, on the endpoint | Unknown malware before it runs, including when the endpoint is offline |
| WildFire | Cloud sandbox analysis of unknown files | Zero-day malware. Verdict changes are pushed back to endpoints. |
| Behavioral threat protection | Monitors causality chains of processes, files, registry, and network activity | Living-off-the-land and fileless attacks, script and macro abuse, and multi-step attacks |
| Exploit protection | Blocks exploitation _techniques_ in protected processes, not specific CVEs | Memory-corruption and logic-flaw exploits, including against unpatched software |
| Anti-ransomware | Monitors and halts encryption-like behavior | Ransomware before data loss |
| Credential-gathering protection | Blocks attempts to access credential stores | Credential theft tools |
| Child process protection | Blocks targeted processes from launching commonly abused child processes | For example, an Office macro launching a script interpreter |

[only XSIAM]

Which modules are available depends on the operating system and the security profiles you assign. For the full list per platform, see [Endpoint protection capabilities](../../protect-your-endpoints/endpoint-security/endpoint-protection/endpoint-protection-capabilities.md) and Endpoint protection modules.

[/only]

[only XDR]

Which modules are available depends on the operating system and the security profiles you assign. For the full list per platform, see Endpoint protection capabilities and Endpoint protection modules.

[/only]

[only CLOUD-RT]

Which modules are available depends on the operating system and the security profiles you assign. For the full list per platform, see [Endpoint protection capabilities](../../endpoint-security/endpoint-protection/endpoint-protection-capabilities.md) and [Endpoint protection modules](../../endpoint-security/endpoint-protection/endpoint-protection-modules.md).

[/only]

### Fileless and memory-based attacks

Fileless and in-memory attacks are handled by several layers working together:

* **Behavioral threat protection** detects malicious sequences of activity, regardless of whether a file is written to disk.
* **Malware protection for scripts and macros** examines PowerShell, JScript, VBScript, and Office macros on Windows.
* **Exploit protection** includes in-process shellcode protection on Windows and memory protection modules on Linux.

### Ransomware

[only XSIAM CLOUD-RT]

The agent blocks ransomware in layers. Local analysis and WildFire stop known and unknown ransomware binaries before they run. Behavioral threat protection and the anti-ransomware module stop encryption activity that starts at runtime. In Cortex, you can then contain the endpoint with [endpoint isolation](../../detect-investigate-and-respond-to-threats/investigation-and-response/response-actions/isolate-an-endpoint.md).

[/only]

[only XDR]

The Cortex XDR agent blocks ransomware in layers. Local analysis and WildFire stop known and unknown ransomware binaries before they run. Behavioral threat protection and the anti-ransomware module stop encryption activity that starts at runtime. In Cortex XDR, you can then contain the endpoint with endpoint isolation.

[/only]

### On-demand and periodic scans

[only XSIAM CLOUD-RT]

The agent prevents threats at execution time, so a scheduled full-disk scan is not required for protection. To find dormant malware, enable a **Periodic Scan** (weekly or monthly) in the malware security profile, or [scan an endpoint on demand](../../detect-investigate-and-respond-to-threats/investigation-and-response/investigate-endpoints/scan-an-endpoint-for-malware.md).

See also [File analysis and protection flow](../../protect-your-endpoints/endpoint-security/endpoint-protection/file-analysis-and-protection-flow.md).

[/only]

[only XDR]

The Cortex XDR agent prevents threats at execution time, so a scheduled full-disk scan is not required for protection. To find dormant malware, enable a **Periodic Scan** (weekly or monthly) in the malware security profile, or scan an endpoint on demand.

See also File analysis and protection flow.

[/only]
