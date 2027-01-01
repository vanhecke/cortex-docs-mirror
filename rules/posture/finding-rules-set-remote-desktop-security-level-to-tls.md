# Set 'Remote Desktop security level' to 'TLS'
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000514
FType: Remote Desktop security level' to 'TLS is not set
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/set-remote-desktop-security-level-to-tls

## Description

Set the Remote Desktop security level to TLS to ensure secure remote connections. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0257]
