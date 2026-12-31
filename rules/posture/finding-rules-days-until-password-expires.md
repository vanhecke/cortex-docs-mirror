# Days Until Password Expires
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SPLUNK_INSTANCE
FID: 160002053
FType: Days Until Password Expires is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/days-until-password-expires

## Description

The setting is used to set days until the password expires once enabled system prompts the change for password post-expiry period. Recommended Value: At most [ 90 ]

## Remediation

Remediation Instructions: Log into the application. Navigate to 'Settings' on the top right of the dashboard. Click on 'Settings' and select 'Password Management' under the 'Users and Authentication' section. Under the 'Expiration' section, enter the suggested value for the 'Days Until The Password Expires' field. Navigate to the bottom of the page and click on the 'Save' button to update the setting.
