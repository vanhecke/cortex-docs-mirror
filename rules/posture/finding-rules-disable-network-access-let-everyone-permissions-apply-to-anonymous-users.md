# Disable 'Network access: Let Everyone permissions apply to anonymous users'
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000580
FType: Let Everyone permissions apply to anonymous users' is not disabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/disable-network-access-let-everyone-permissions-apply-to-anonymous-users

## Description

Disable 'Network access: Let Everyone permissions apply to anonymous users' to remove default permissions that could be exploited by anonymous users. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0261]
