# Force relogin after Login-As-User
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SALESFORCE_ORGANIZATION
FID: 160000117
FType: Force relogin after Login-As-User is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/force-relogin-after-login-as-user

## Description

Force relogin after Login-As-User. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From the Setup page search 'Session Settings' in the quick find box and go to it. In the 'Session Settings' section set the suggested value for the 'Force relogin after Login-As-User' check box. Click 'save' at the bottom of the page.
