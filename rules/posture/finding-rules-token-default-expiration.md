# Token Default Expiration
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SPLUNK_INSTANCE
FID: 160002063
FType: Token Default Expiration is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/token-default-expiration

## Description

The setting is used to set the default expiration time for tokens created where expiration is not set individually. Recommended Value: Should not be equal to [ never ]

## Remediation

Remediation Instructions: Log into the application. Navigate to 'Settings' on the top right of the dashboard. Click on the Settings and select 'Tokens' under the 'Users and Authentication' section. Click on the 'Token Settings' button. Set the 'Token Authentication' toggle button to the suggested option on the 'Token Settings' pop window. Enter the suggested value in the 'Default Expiration' field in a relative time (Example: +10m, +20h, +30d) format. Click on the 'Save' button and close the pop window.
