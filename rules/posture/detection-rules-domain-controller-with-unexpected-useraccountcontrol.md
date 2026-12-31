# Domain Controller with unexpected UserAccountControl
Sev: High
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: SERVER
Clouds: ON_PREM
GenFinding: no
Tactic: TA0003 (TA0003); TA0112 (TA0112)
Tech: T1207 (T1207)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/domain-controller-with-unexpected-useraccountcontrol

## Description

Identifies Domain Controllers with an unexpected UserAccountControl value. A RW DC should have UAC 532480 (SERVER_TRUST_ACCOUNT TRUSTED_FOR_DELEGATION) and a RODC should have UAC 83890176. An inconsistent value may indicate a misconfiguration or compromise.

## Remediation

Investigate the Domain Controller with the unexpected UserAccountControl value. Verify the UAC attribute matches the expected value: 532480 (0x82000) for Read/Write DCs or 83890176 (0x5001000) for Read-Only DCs. If the value is incorrect, check if the DC was properly promoted and review the AD replication status. An unexpected UAC may indicate a rogue domain controller.
