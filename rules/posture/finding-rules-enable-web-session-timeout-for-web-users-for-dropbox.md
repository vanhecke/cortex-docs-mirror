# Enable web session timeout for web users for Dropbox
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000362
FType: Web session timeout for web users for Dropbox is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-web-session-timeout-for-web-users-for-dropbox

## Description

Set session timeouts for Dropbox web users to log them out after inactivity, reducing unauthorized access risks. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: How to require session policies for Dropbox users Sign in to dropbox.com with your admin credentials. Click Admin Console. Click Settings. Under Additional Settings, click Web session control. Set the setting next to Fixed session length to 1 week or less. It is also suggested, but not mandatory for compliance, to set the setting next to Idle session length to 30 minutes or less. Click Save changes.
