# Disable Anonymous enumeration of shares
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000618
FType: Anonymous enumeration of shares is not disabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/disable-anonymous-enumeration-of-shares

## Description

Disable Anonymous enumeration of shares to protect network shares from being accessed and enumerated by anonymous users. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0261]
