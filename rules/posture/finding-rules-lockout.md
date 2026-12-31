# Lockout
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SPLUNK_INSTANCE
FID: 160002058
FType: Lockout is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/lockout

## Description

The setting is used to enable locking a user out of the system after a certain number of failed login attempts. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Navigate to 'Settings' on the top right of the dashboard. Click on 'Settings' and select 'Password Management' under the 'Users and Authentication' section. Under the 'Lockout' section, select the suggested option. Navigate to the bottom of the page and click on the 'Save' button to update the setting.
