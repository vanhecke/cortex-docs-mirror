# Days between password changes
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WEBEX_ORGANIZATION
FID: 160002149
FType: Minimum days between password changes is misconfigured (Webex-video)
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/days-between-password-changes

## Description

This setting is used to set password expiry. When the password expires, the system will prompt a user to change the password upon the next login. Recommended Value: Should be equal to [ 90 ]

## Remediation

Remediation Instructions: Log into the application. Navigate to the 'Management' section from the left panel. Click on the 'Organization Settings'. Navigate to the 'Authentication' section. Navigate to the 'Password policy' section. Enter the suggested value for the 'Days between password changes' drop-down.
