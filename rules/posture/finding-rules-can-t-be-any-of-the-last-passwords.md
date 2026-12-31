# Can't be any of the last passwords
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WEBEX_ORGANIZATION
FID: 160002150
FType: Can't be any of the last passwords is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/can-t-be-any-of-the-last-passwords

## Description

By using this setting organization's user can not use the last password to set the current password. Recommended Value: At least [ 3 ]

## Remediation

Remediation Instructions: Log into the application. Navigate to the 'Management' section from the left panel. Click on the 'Organization Settings'. Navigate to the 'Authentication' section. Navigate to the 'Password policy' section. Select the suggested value for the 'Password Can't be any of the last' drop-down.
