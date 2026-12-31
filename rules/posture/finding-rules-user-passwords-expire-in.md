# User passwords expire in
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SALESFORCE_ORGANIZATION
FID: 160000114
FType: User passwords expire in is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/user-passwords-expire-in

## Description

The length of time until a user password expires and must be changed. Recommended Value: Should be equal to [ 30 Days ]

## Remediation

Remediation Instructions: From the Setup page search 'Password Policies' in the quick find box and go to it. Select the suggested value from the 'User passwords expire in' drop down. Click 'save' at the bottom of the table.
