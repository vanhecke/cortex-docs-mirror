# Ensure MailTips are enabled for end users
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000319
FType: MailTips are enabled for end users is not ensured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/ensure-mailtips-are-enabled-for-end-users

## Description

Ensure MailTips are enabled for end users, Improves user experience and security by enabling MailTips. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: To enable MailTips, use the Exchange Online PowerShell Module: Run Microsoft Exchange Online PowerShell Module Connect using Connect-ExchangeOnline Run the following PowerShell command: Set-OrganizationConfig -MailTipsAllTipsEnabled $true -MailTipsExternalRecipientsTipsEnabled $true -MailTipsGroupMetricsEnabled $true -MailTipsLargeAudienceThreshold '25'
