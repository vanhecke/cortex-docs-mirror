# Enable Gatekeeper in macOS
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000567
FType: Gatekeeper in macOS is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-gatekeeper-in-macos

## Description

Enable Gatekeeper in macOS to ensure only trusted software runs on the system by validating app sources. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0257]
