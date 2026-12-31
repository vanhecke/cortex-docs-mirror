# Ensure mailbox auditing for all users is Enabled
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000318
FType: Ensure mailbox auditing for all users is is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/ensure-mailbox-auditing-for-all-users-is-enabled

## Description

Ensure mailbox auditing for all users is Enabled, Improves security by enabling mailbox auditing to track user activity. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: To enable mailbox auditing for all users: Connect to Exchange Online using Connect-ExchangeOnline. Run the following PowerShell command:Set-OrganizationConfig -AuditDisabled $false For each unconfigured MailBox of type Resource Mailboxes, Public Folder Mailboxes or DiscoverySearch Mailbox run:Get-Mailbox -Filter "Name -eq 'MailBox name'" Set-Mailbox -AuditEnabled $true
