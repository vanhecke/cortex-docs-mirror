# NTLMv1 allowed on Domain Controller
Sev: High
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: SERVER
Clouds: ON_PREM
GenFinding: no
Tactic: TA0006 (TA0006); TA0008 (TA0008)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ntlmv1-allowed-on-domain-controller

## Description

Identifies Domain Controllers where NTLMv1 authentication is allowed (LmCompatibilityLevel < 5). NTLMv1 responses can be cracked trivially using rainbow tables or relayed to compromise accounts.

## Remediation

Set LmCompatibilityLevel to 5 on the Domain Controller to enforce NTLMv2 only. Configure via Group Policy: Computer Configuration > Policies > Windows Settings > Security Settings > Local Policies > Security Options > 'Network security: LAN Manager authentication level' = 'Send NTLMv2 response only. Refuse LM & NTLM'.
