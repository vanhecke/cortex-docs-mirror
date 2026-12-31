# Turn off plus addressing for your organization
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_OUTLOOK_TENANT
FID: 160001371
FType: Turn off plus addressing for your organization is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/turn-off-plus-addressing-for-your-organization

## Description

Plus addressing allows users to use unique, receive-only emails that are extensions of their actual email address. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log in to 'Exchange admin center'. Navigate to 'Settings' page from left panel. Click on 'Mail flow' setting name. On the 'Mail flow settings' panel, select suggested value for 'Turn off plus addressing for your organization' under 'General' section. Click on 'Save'.
