# Turn on Microsoft Defender for Endpoint sensor
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000488
FType: Microsoft Defender for Endpoint sensor is not turned on
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/turn-on-microsoft-defender-for-endpoint-sensor

## Description

Activate the Microsoft Defender for Endpoint sensor to enhance endpoint security. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0257]
