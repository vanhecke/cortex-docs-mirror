# Password For SMTP Authentication
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SPLUNK_INSTANCE
FID: 160002070
FType: Password For SMTP Authentication is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/password-for-smtp-authentication

## Description

This setting is used the password to use when authenticating with the SMTP server. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Navigate to 'Settings' on the top right of the dashboard. Click on 'Server Settings' under the 'System' section. Click on the 'Email Settings'. Enter the password to be used for SMTP authentication under 'Mail Server Settings'. Navigate to the bottom of the page and click on the 'Save' button.
