# Cortex XDR Agent offline protection
> Learn how the Cortex XDR agent protects offline endpoints and which functions resume after reconnection to Cortex.
Applies to: XSIAM CLOUD-RT
Other versions: XDR `../../insights-and-tips-cortex-xdr/endpoint-and-cortex-xdr-agent-management/cortex-xdr-agent-offline-protection.md`
src: cortex-xsiam/insights-and-tips-cortex-xsiam/endpoint-and-agent-management/cortex-xdr-agent-offline-protection, cortex-cloud-runtime-security/insights-and-tips-cortex-cloud/endpoint-and-cortex-xdr-agent-management/cortex-xdr-agent-offline-protection

Most Cortex XDR agent prevention capabilities run locally on the endpoint, so the endpoint stays protected when it is disconnected from Cortex, for example when a laptop is offline or traveling. Capabilities that depend on cloud services or the tenant resume when the agent reconnects.

| Capability | Offline? | Notes |
|---|---|---|
| Local analysis (machine learning and static rules) | ✅ Yes | Issues a local verdict for unknown files without connectivity. |
| WildFire verdicts | Partly | Cached verdicts are used locally. New cloud verdicts and WildFire sandbox analysis need connectivity. |
| Behavioral threat protection | ✅ Yes | Runs on the endpoint and stops malicious causality chains with agent-side actions. |
| Exploit protection, anti-ransomware, and credential-gathering protection | ✅ Yes | Enforced by the agent according to the last policy it received. |
| Endpoint hardening (host firewall, device control, disk encryption) | ✅ Yes | Last policy received is enforced. Location-based host firewall rules re-evaluate the network location after a network change. |
| Policy and content updates | ❌ No | Received at the next check-in. |
| EDR data and issues in the tenant | ❌ No | Data reaches Cortex only when the agent reconnects. |
| Response actions (isolation, Live Terminal, malware scan, script execution) | ❌ No | Delivered to the agent at its next heartbeat. |

For details of each module, see [Endpoint protection capabilities](../../protect-your-endpoints/endpoint-security/endpoint-protection/endpoint-protection-capabilities.md) and [File analysis and protection flow](../../protect-your-endpoints/endpoint-security/endpoint-protection/file-analysis-and-protection-flow.md).

[only XSIAM]

**Note:**
To collect forensic evidence from a machine that has no network connection or no agent, use [offline triage collection](../../detect-investigate-and-respond-to-threats/investigation-and-response/forensics/data-collection/triage/offline-triage-collection.md).

[/only]

[only CLOUD-RT]

**Note:**
To collect forensic evidence from a machine that has no network connection or no agent, use offline triage collection.

[/only]
