# Enable reply-all storm protection
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_OUTLOOK_TENANT
FID: 160001376
FType: Reply-all storm protection is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-reply-all-storm-protection

## Description

Feature that helps prevent the chaotic spread of emails when a user accidentally uses the 'Reply All' button on an email sent to a large distribution list. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log in to 'Exchange admin center'. Navigate to 'Settings' page from left panel. Click on 'Mail flow' setting name. On the 'Mail flow settings' panel, select suggested value for 'Enable reply-all storm protection' under 'Reply-all Storm Protection' section. Click on 'Save'.
