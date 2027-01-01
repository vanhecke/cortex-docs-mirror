# Restrict anonymous access to named pipes and Shares
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000595
FType: Anonymous access to named pipes and Shares is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/restrict-anonymous-access-to-named-pipes-and-shares

## Description

Restrict anonymous access to named pipes and shares to enhance security by limiting access to these resources. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0257]
