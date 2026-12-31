# Maximum invalid login attempts for Salesforce
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000397
FType: Maximum invalid login attempts for Salesforce is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/maximum-invalid-login-attempts-for-salesforce

## Description

Limit the number of invalid login attempts in Salesforce to prevent brute force attacks. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From Setup, enter Password Policies in the Quick Find box, then select Password Policies. Under Maximum invalid login attempts, select Lockout users after X failed login attempts and set the number of attempts to your desired limit.
