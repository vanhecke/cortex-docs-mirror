# Maximum invalid login attempts
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SALESFORCE_ORGANIZATION
FID: 160000101
FType: Maximum invalid login attempts is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/maximum-invalid-login-attempts

## Description

The number of login failures allowed for a user before the user is locked out. Recommended Value: Should be equal to [ Three Attempts ]

## Remediation

Remediation Instructions: From the Setup page search 'Password Policies' in the quick find box and go to it. Select the suggested value from the 'Maximum invalid login attempts' drop down. Click 'save' at the bottom of the table.
