# Log inactive users out authentication
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SHAREFILE_ACCOUNT
FID: 160002802
FType: Log inactive users out authentication is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/log-inactive-users-out-authentication

## Description

Inactive users can be signed out of the account after a chosen duration of inactivity. Recommended Value: Should be one of these values: [ 15 minutes ], [ 30 minutes ]

## Remediation

Remediation Instructions: Log into the application. Click on the gear icon of 'Setting' from the left panel. Click on 'Admin Settings'. Click on the 'Security' option from the extended left panel. Click on 'Login & Security Policy'. Navigate to 'Authentication'. Select the suggested value from the 'Log inactive users out after' dropdown. Click on the 'Save' button.
