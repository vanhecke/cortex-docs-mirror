# Turn on modern authentication for Outlook 2013 for Windows and later
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_OUTLOOK_TENANT
FID: 160001373
FType: Modern authentication for Outlook 2013 for Windows and later is not turned on
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/turn-on-modern-authentication-for-outlook-2013-for-windows-and-later

## Description

Modern authentication in Exchange Online provides various ways to increase security in your organization with features like conditional access and multi-factor authentication (MFA). When you turn on modern authentication, Outlook 2013 for Windows or later will require it to sign in to Exchange Online mailboxes. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log in to 'Microsoft 365 admin center'. From the left panel, click on 'Show all'. Under 'Settings' option select 'Org settings'. On the 'Org settings' page, under 'Services' tab select 'Modern authentication'. On the 'Modern authentication' panel, select suggested value for 'Turn on modern authentication for Outlook 2013 for Windows and later'. Click on 'Save'.
