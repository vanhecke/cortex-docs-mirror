# Domain Controller with unexpected UserAccountControl

ID: posture/detection-rules-domain-controller-with-unexpected-useraccountcontrol
Severity: High
Type: Detection
MITRE: T1207 (T1207) (T1207)
Tactics: TA0003 (TA0003) (TA0003), TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies Domain Controllers with an unexpected UserAccountControl value. A RW DC should have UAC 532480 (SERVER_TRUST_ACCOUNT TRUSTED_FOR_DELEGATION) and a RODC should have UAC 83890176. An inconsistent value may indicate a misconfiguration or compromise.

## Response

Investigate the Domain Controller with the unexpected UserAccountControl value. Verify the UAC attribute matches the expected value: 532480 (0x82000) for Read/Write DCs or 83890176 (0x5001000) for Read-Only DCs. If the value is incorrect, check if the DC was properly promoted and review the AD replication status. An unexpected UAC may indicate a rogue domain controller.
