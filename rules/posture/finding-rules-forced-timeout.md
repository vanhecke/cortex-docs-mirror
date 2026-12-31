# Forced timeout
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CELONIS_INSTANCE
FID: 160003008
FType: Forced timeout is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/forced-timeout

## Description

This setting will set the time after which users will be asked to login again. Recommended Value: At most [ 1440 ]

## Remediation

Remediation Instructions: Log into the application. Navigate to and click on 'Admin & Settings' from the left panel. Click on the gear icon of 'Settings' from the extended left panel. Navigate to the 'Session Timeout Settings' section. Enable the toggle button next to 'Session Timeout Settings'. Enter the suggested value for the 'Forced timeout'. Click the 'Save' button.
