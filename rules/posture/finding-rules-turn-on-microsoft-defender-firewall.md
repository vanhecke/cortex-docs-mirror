# Turn on Microsoft Defender Firewall
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000503
FType: Microsoft Defender Firewall is not turned on
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/turn-on-microsoft-defender-firewall

## Description

Turn on Microsoft Defender Firewall to protect against network threats. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0261]
