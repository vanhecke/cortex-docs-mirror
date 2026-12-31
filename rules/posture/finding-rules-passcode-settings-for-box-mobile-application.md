# Passcode settings for box mobile application
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: BOX_ORGANIZATION
FID: 160000720
FType: Passcode settings for box mobile application is not properly configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/passcode-settings-for-box-mobile-application

## Description

This setting sets the threshold for the amount of inactivity before an application-specific passcode is required. Recommended Value: Should be one of these values: [ After 1 minute of inactivity ], [ After 2 minutes of inactivity ], [ After 5 minutes of inactivity ], [ After 15 minutes of inactivity ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Admin Console' at the bottom left corner. Click on 'Enterprise Settings' in the left menu. Click on 'Mobile' under the navigation tab. Navigate to the 'Passcode Settings for Box Mobile Application' section. Click on the dropdown & select the suggested value for 'Require passcode lock'. Click on the 'Save' button.
