# Turn off SMTP AUTH protocol for your organization
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_OUTLOOK_TENANT
FID: 160001374
FType: Turn off SMTP AUTH protocol for your organization is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/turn-off-smtp-auth-protocol-for-your-organization

## Description

The SMTP AUTH protocol is used for SMTP client email submissions, typically on TCP port 587. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log in to 'Exchange admin center'. Navigate to 'Settings' page from left panel. Click on 'Mail flow' setting name. On the 'Mail flow settings' panel, select suggested value for 'Turn off SMTP AUTH protocol for your organization' under 'Security' section. Click on 'Save'.
