# Enforce password history for Salesforce
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000401
FType: Password history for Salesforce is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enforce-password-history-for-salesforce

## Description

Maintain a password history policy in Salesforce to prevent users from reusing old passwords. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From Setup, enter Password Policies in the Quick Find box, then select Password Policies. Under Enforce password history, select 3 or more passwords remembered.
