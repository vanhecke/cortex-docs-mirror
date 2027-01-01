# Disable 'Allow Basic authentication' for WinRM Client
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000604
FType: Allow Basic authentication' for WinRM Client is not disabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/disable-allow-basic-authentication-for-winrm-client

## Description

Disable 'Allow Basic authentication' for WinRM Client to prevent the use of basic authentication in Windows Remote Management (WinRM), enhancing security. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0257]
