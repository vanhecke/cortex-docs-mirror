# Username For SMTP Authentication
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SPLUNK_INSTANCE
FID: 160002069
FType: Username For SMTP Authentication is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/username-for-smtp-authentication

## Description

This setting is used to enter Username to use when authenticating with the SMTP server. If empty authentication restricted. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Navigate to 'Settings' on the top right of the dashboard. Click on 'Server Settings' under the 'System' section. Click on the 'Email Settings'. Enter the suggested Username to be used for SMTP authentication under 'Mail Server Settings'. Navigate to the bottom of the page and click on the 'Save' button.
