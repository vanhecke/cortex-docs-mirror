# Turn on Microsoft Defender Antivirus
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000493
FType: Microsoft Defender Antivirus is not turned on
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/turn-on-microsoft-defender-antivirus

## Description

Turn on Microsoft Defender Antivirus to protect against malware and other threats. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0257]
