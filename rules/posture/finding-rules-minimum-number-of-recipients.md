# Minimum number of recipients
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_OUTLOOK_TENANT
FID: 160001377
FType: Minimum number of recipients is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/minimum-number-of-recipients

## Description

Includes recipients in the 'To,' 'Cc,' and 'Bcc' fields. While you might be able to attempt to send to more than 100 recipients, many mail systems will reject the message or deliver it inconsistently. Recommended Value: At most [ 2500 ]

## Remediation

Remediation Instructions: Log in to 'Exchange admin center'. Navigate to 'Settings' page from left panel. Click on 'Mail flow' setting name. On the 'Mail flow settings' panel, select suggested value for 'Minimum number of recipients' under 'Reply-all Storm Protection' section. Click on 'Save'.
