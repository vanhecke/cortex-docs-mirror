# Login with Password
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DOCHUB_ORGANIZATION
FID: 160002620
FType: Login with Password is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/login-with-password

## Description

This setting allows users to log in with a password. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the application. Select your organization under 'ORGANIZATIONS' section from left panel. Click on 'Settings' from the left panel. Click on 'Security' from the left menu. Navigate to the 'Providers' for the Authentication setting. Select the suggested value against 'Password (managed by DocHub)'. Click the 'Save Changes' button.
