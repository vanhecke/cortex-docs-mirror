# Minimum number of reply-alls
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_OUTLOOK_TENANT
FID: 160001378
FType: Minimum number of reply-alls is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/minimum-number-of-reply-alls

## Description

Response email is sent to everyone included in the original email's 'To' and 'Cc' fields, along with the original sender. Recommended Value: At most [ 10 ]

## Remediation

Remediation Instructions: Log in to 'Exchange admin center'. Navigate to 'Settings' page from left panel. Click on 'Mail flow' setting name. On the 'Mail flow settings' panel, select suggested value for 'Minimum number of reply-alls' under 'Reply-all Storm Protection' section. Click on 'Save'.
