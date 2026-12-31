# Mobile Passcode Authentication
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SLACK_ORGANIZATION
FID: 160001933
FType: Mobile Passcode Authentication is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/mobile-passcode-authentication

## Description

When enabled, all members who access Slack from a unmanaged mobile device will be required to enter a passcode after a set amount of time away from the app. Recommended Value: Should be one of these values: [ Immediately ], [ After 5 minutes ], [ After 15 minutes ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Manage Organization' in the top right corner. Click on 'Security' from the left panel and click on 'Security settings'. Navigate to the 'Device setting' section. Navigate to the 'Mobile Passcode' section. Click on the 'Enable' button. Select the suggested value from the 'Require mobile passcode' dropdown. Select the 'Don’t show any message content in notifications' option from notification previews. Click the 'Save' button.
