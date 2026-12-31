# Turn on sending from aliases
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_OUTLOOK_TENANT
FID: 160001372
FType: Sending from aliases is not turned on
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/turn-on-sending-from-aliases

## Description

This feature allows employees to send emails from multiple addresses associated with their account, while receiving replies in their main inbox. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log in to 'Exchange admin center'. Navigate to 'Settings' page from left panel. Click on 'Mail flow' setting name. On the 'Mail flow settings' panel, select suggested value for 'Turn on sending from aliases' under 'General' section. Click on 'Save'.
