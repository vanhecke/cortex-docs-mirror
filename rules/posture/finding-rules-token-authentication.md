# Token Authentication
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SPLUNK_INSTANCE
FID: 160002062
FType: Token Authentication is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/token-authentication

## Description

The setting is used to authenticate token at any time if the Splunk platform account has the appropriate permissions. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Navigate to 'Settings' on the top right of the dashboard. Click on the Settings and select 'Tokens' under the 'Users and Authentication' section. Click on the 'Token Settings' button. Set the 'Token Authentication' toggle button to the suggested option on the 'Token Settings' pop window. Click on the 'Save' button. Close the pop window for 'Token Settings'.
