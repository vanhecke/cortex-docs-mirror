# Enable Microsoft Defender Antivirus email scanning
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000620
FType: Microsoft Defender Antivirus email scanning is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-microsoft-defender-antivirus-email-scanning

## Description

Enable Microsoft Defender Antivirus email scanning to detect and block malware in email communications. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0261]
