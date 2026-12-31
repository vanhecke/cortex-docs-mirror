# SSO guest exclusions
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SLACK_ORGANIZATION
FID: 160001955
FType: SSO guest exclusions is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/sso-guest-exclusions

## Description

Organization can maintain list of guest users who are excluded from SSO guest sign up method. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Manage Organization' in the top right corner. Click on 'Security' from the left panel and click on the 'SSO settings' option. Navigate to 'Allow sign in with email and password' and go to 'Allow users to sign in with email and password and bypass SSO' Click on the 'Enable' button. Select the suggested value for the 'SSO guest exclusions' checkbox. Click on the 'Save' button.
