# Block duration
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_OUTLOOK_TENANT
FID: 160001379
FType: Duration is not blocked
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/block-duration

## Description

Tells for how long Domain, email address, or file is prohibited from being used or accessed. By default, block entries for these items expire after 30 days. Blocks for IP addresses and spoofed senders typically never expire. Recommended Value: At least [ 12 ]

## Remediation

Remediation Instructions: Log in to 'Exchange admin center'. Navigate to 'Settings' page from left panel. Click on 'Mail flow' setting name. On the 'Mail flow settings' panel, select suggested value for 'Block duration' under 'Reply-all Storm Protection' section. Click on 'Save'.
