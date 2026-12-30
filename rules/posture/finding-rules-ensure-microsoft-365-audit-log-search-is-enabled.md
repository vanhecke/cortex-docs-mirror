# Ensure Microsoft 365 audit log search is Enabled

ID: posture/finding-rules-ensure-microsoft-365-audit-log-search-is-enabled
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Enable Microsoft 365 audit log search to track and review user activities. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: To enable Microsoft 365 audit log search, use the Microsoft 365 Admin Center: Log in as an administrator Navigate to the Microsoft Purview compliance portal by going to https://compliance.office.com Under Solutions, select Audit. Click Start recording user and admin activity next to the information warning at the top. Click Yes on the dialog box to confirm. To enable Microsoft 365 audit log search via Exchange Online PowerShell: Connect to Exchange Online using Connect-ExchangeOnline Run the following PowerShell command: Set-AdminAuditLogConfig -UnifiedAuditLogIngestionEnabled $true
