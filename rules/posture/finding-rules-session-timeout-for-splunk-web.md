# Session Timeout For Splunk Web
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SPLUNK_INSTANCE
FID: 160002930
FType: Session Timeout is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/session-timeout-for-splunk-web

## Description

This setting is used to set session timeout for Splunk Web. Recommended Value: Should be equal to [ 30m ]

## Remediation

Remediation Instructions: Log into the application. Navigate to 'Settings' on the top right of the dashboard. Click on the 'Server Settings' under the 'System' section. Click on the 'General Settings'. Enter the suggested Session timeout value, as relative time modifiers, for example, 3h, 100s, 6d. Navigate to the bottom of the page and click on the 'Save' button.
