# Enable Microsoft Defender Antivirus scanning of downloaded files and attachments
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000622
FType: Microsoft Defender Antivirus scanning of downloaded files and attachments is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-microsoft-defender-antivirus-scanning-of-downloaded-files-and-attachments

## Description

Enable Microsoft Defender Antivirus scanning of downloaded files and attachments to protect against threats from downloaded content. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0261]
