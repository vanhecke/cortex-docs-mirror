# Set LAN Manager authentication level to 'Send NTLMv2 response only. Refuse LM & NTLM'
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000603
FType: LAN Manager authentication level to 'Send NTLMv2 response only. Refuse LM & NTLM is not set
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/set-lan-manager-authentication-level-to-send-ntlmv2-response-only-refuse-lm-ntlm

## Description

Set LAN Manager authentication level to 'Send NTLMv2 response only. Refuse LM & NTLM' to enforce stronger authentication protocols, preventing weaker authentication methods. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0261]
