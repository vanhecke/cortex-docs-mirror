# Ensure MailTips are enabled for end users

ID: posture/finding-rules-ensure-mailtips-are-enabled-for-end-users
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Ensure MailTips are enabled for end users, Improves user experience and security by enabling MailTips. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: To enable MailTips, use the Exchange Online PowerShell Module: Run Microsoft Exchange Online PowerShell Module Connect using Connect-ExchangeOnline Run the following PowerShell command: Set-OrganizationConfig -MailTipsAllTipsEnabled $true -MailTipsExternalRecipientsTipsEnabled $true -MailTipsGroupMetricsEnabled $true -MailTipsLargeAudienceThreshold '25'
