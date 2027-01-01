# Disable SMBv1 server
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000579
FType: SMBv1 server is not disabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/disable-smbv1-server

## Description

Disable SMBv1 server to stop the server from using the outdated and vulnerable SMBv1 protocol, enhancing network security. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0257]
