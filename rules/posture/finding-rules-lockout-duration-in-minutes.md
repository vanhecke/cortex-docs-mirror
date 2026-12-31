# Lockout Duration In Minutes
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SPLUNK_INSTANCE
FID: 160002061
FType: Lockout Duration In Minutes is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/lockout-duration-in-minutes

## Description

The setting is used to set the Lockout duration in minutes, to be specific how many minutes the user must wait before they can attempt to log in again. Recommended Value: At least [ 30 ]

## Remediation

Remediation Instructions: Log into the application. Navigate to 'Settings' on the top right of the dashboard. Click on 'Settings' and select 'Password Management' under the 'Users and Authentication' section. Under the 'Lockout' section, enter the suggested value for 'Lockout Duration In Minutes'. Navigate to the bottom of the page and click on the 'Save' button to update the setting.
