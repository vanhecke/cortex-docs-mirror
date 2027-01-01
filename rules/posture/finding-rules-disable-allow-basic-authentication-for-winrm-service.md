# Disable 'Allow Basic authentication' for WinRM Service
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000605
FType: Allow Basic authentication' for WinRM Service is not disabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/disable-allow-basic-authentication-for-winrm-service

## Description

Disable 'Allow Basic authentication' for WinRM Service to ensure basic authentication is not used for WinRM service, protecting against insecure authentication methods. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0257]
