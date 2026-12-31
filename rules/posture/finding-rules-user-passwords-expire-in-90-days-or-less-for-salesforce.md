# User passwords expire in 90 days or less for Salesforce
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000400
FType: User passwords expire in 90 days or less for Salesforce is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/user-passwords-expire-in-90-days-or-less-for-salesforce

## Description

Implement a password expiration policy of 90 days or less for Salesforce accounts to ensure password freshness. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From Setup, enter Password Policies in the Quick Find box, then select Password Policies. Under User passwords expire in, select 90 days or less.
