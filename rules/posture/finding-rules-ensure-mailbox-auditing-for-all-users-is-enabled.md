# Ensure mailbox auditing for all users is Enabled

ID: posture/finding-rules-ensure-mailbox-auditing-for-all-users-is-enabled
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Ensure mailbox auditing for all users is Enabled, Improves security by enabling mailbox auditing to track user activity. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: To enable mailbox auditing for all users: Connect to Exchange Online using Connect-ExchangeOnline. Run the following PowerShell command:Set-OrganizationConfig -AuditDisabled $false For each unconfigured MailBox of type Resource Mailboxes, Public Folder Mailboxes or DiscoverySearch Mailbox run:Get-Mailbox -Filter "Name -eq 'MailBox name'" Set-Mailbox -AuditEnabled $true
