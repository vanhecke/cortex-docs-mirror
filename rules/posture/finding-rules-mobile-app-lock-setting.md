# Mobile App Lock Setting
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: PAGERDUTY_INSTANCE
FID: 160001632
FType: Mobile App Lock Setting is not properly configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/mobile-app-lock-setting

## Description

This setting allows setting the timeout to trigger the Mobile App Session Locking. Recommended Value: At most [ 10 ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Profile' icon at the top right corner. Click on the 'Account Settings' option. Click on the 'Mobile Security Settings' tab. Select the 'On' option from 'Mobile App Lock Setting' dropdown. Select the suggested value for the 'App Lock Timeout Setting (in minutes)' dropdown. Click on the 'Save Changes' button.
