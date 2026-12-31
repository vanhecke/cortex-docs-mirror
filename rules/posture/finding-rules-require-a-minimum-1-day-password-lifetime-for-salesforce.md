# Require a minimum 1 day password lifetime for Salesforce
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000398
FType: Minimum 1 day password lifetime for Salesforce is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/require-a-minimum-1-day-password-lifetime-for-salesforce

## Description

Set a minimum password lifetime of one day for Salesforce accounts to discourage frequent password changes. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From Setup, enter Password Policies in the Quick Find box, then select Password Policies. Select Require a minimum 1 day password lifetime.
