# Disable sending unencrypted password to third-party SMB servers
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000624
FType: Sending unencrypted password to third-party SMB servers is not disabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/disable-sending-unencrypted-password-to-third-party-smb-servers

## Description

Disable sending unencrypted passwords to third-party SMB servers to protect against credential interception. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0257]
