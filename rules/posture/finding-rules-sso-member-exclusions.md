# SSO member exclusions
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SLACK_ORGANIZATION
FID: 160001940
FType: SSO member exclusions is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/sso-member-exclusions

## Description

Allows selected members in the organization to sign in with a username and password. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Manage Organization' in the top right corner. Click on 'Security' from the left panel and click on the 'SSO settings' option. Navigate to 'Allow sign in with email and password' and click on the 'edit' button. Select the suggested value for 'Allow users to sign in with email and password and bypass SSO'. Click on the 'Save' button.
