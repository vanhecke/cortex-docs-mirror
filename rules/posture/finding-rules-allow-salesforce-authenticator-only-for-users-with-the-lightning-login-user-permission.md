# Allow Salesforce Authenticator only for users with the Lightning Login User permission
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SALESFORCE_ORGANIZATION
FID: 160000170
FType: Allow Salesforce Authenticator only for users with the Lightning Login User permission is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-salesforce-authenticator-only-for-users-with-the-lightning-login-user-permission

## Description

If enabled (true), only users with the Lightning Login User permission can log in with Salesforce Authenticator instead of a password. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From the Setup page search 'Session Settings' in the quick find box and go to it. Set the suggested value for the 'Allow only for users with the Lightning Login User permission' check box. Click 'save' at the bottom of the page.
