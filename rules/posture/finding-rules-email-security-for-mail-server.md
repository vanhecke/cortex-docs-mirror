# Email Security For Mail Server
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SPLUNK_INSTANCE
FID: 160002068
FType: Email Security For Mail Server is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/email-security-for-mail-server

## Description

This setting is used to enable SSL or TLS for emails for enhanced security. Recommended Value: Should be equal to [ Enable TLS ]

## Remediation

Remediation Instructions: Log into the application. Navigate to 'Settings' on the top right of the dashboard. Click on the 'Server Settings' under the 'System' section. Click on 'Email Settings'. Select the suggested value for 'Email security' under 'Mail Server Settings'. Navigate to the bottom of the page and click on the 'Save' button.
