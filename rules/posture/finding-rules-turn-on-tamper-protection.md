# Turn on Tamper Protection
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000491
FType: Tamper Protection is not turned on
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/turn-on-tamper-protection

## Description

Enable Tamper Protection to prevent unauthorized changes to Microsoft Defender Antivirus settings. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0261]
