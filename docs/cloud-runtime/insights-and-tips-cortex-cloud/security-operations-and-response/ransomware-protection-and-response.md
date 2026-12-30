# Ransomware protection and response

Path: Cortex Cloud Runtime Security > Insights & tips - Cortex Cloud > Security operations and response > Ransomware protection and response
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/insights-and-tips-cortex-cloud/security-operations-and-response/ransomware-protection-and-response
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/insights-and-tips-cortex-xdr/security-operations-and-response/ransomware-protection-and-response
Applies to: Cortex Cloud, Cortex XDR
Products: cortex-cloud-runtime, cortex-cloud
Summary: Prevent, investigate, and recover from ransomware attacks in Cortex Cloud.

Cortex Cloud stops ransomware in layers, so an attack that gets past one layer is caught by the next.

| Stage | Capability |
| --- | --- |
| Before execution | Local analysis (machine learning) and WildFire verdicts block known and unknown ransomware binaries. |
| Initial access and execution | Exploit protection, behavioral threat protection, and child process protection stop exploits, malicious macros, and script-based loaders. |
| Encryption | The anti-ransomware module detects and halts encryption-like behavior. |
| Spread | Isolate the endpoint manually, or automatically from a playbook, to stop lateral movement. |
| Investigation | The causality chain and case timeline show the root cause and every affected asset. |
| Recovery | Restore quarantined files, run remediation, and verify with a malware scan. |
