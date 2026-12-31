# Turn on Microsoft Defender Credential Guard
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000507
FType: Microsoft Defender Credential Guard is not turned on
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/turn-on-microsoft-defender-credential-guard

## Description

Enable Microsoft Defender Credential Guard to protect against credential theft. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0261]
