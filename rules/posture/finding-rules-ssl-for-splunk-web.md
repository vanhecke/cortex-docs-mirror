# SSL For Splunk Web
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SPLUNK_INSTANCE
FID: 160002073
FType: SSL For Splunk Web is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/ssl-for-splunk-web

## Description

This setting is used to set SSL (HTTPS) to be enabled in Splunk Web. Recommended Value: Should be equal to [ Yes ]

## Remediation

Remediation Instructions: Log into the application. Navigate to 'Settings' on the top right of the dashboard. Click on the 'Server Settings' under the 'System' section. Click on the 'General Settings'. Select the suggested option for 'Enable SSL (HTTPS)' under the Splunk Web section. Navigate to the bottom of the page and click on the 'Save' button.
