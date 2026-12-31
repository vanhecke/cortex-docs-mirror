# Ensure Microsoft 365 audit log search is Enabled
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000478
FType: Ensure Microsoft 365 audit log search is is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/ensure-microsoft-365-audit-log-search-is-enabled

## Description

Enable Microsoft 365 audit log search to track and review user activities. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: To enable Microsoft 365 audit log search, use the Microsoft 365 Admin Center: Log in as an administrator Navigate to the Microsoft Purview compliance portal by going to https://compliance.office.com Under Solutions, select Audit. Click Start recording user and admin activity next to the information warning at the top. Click Yes on the dialog box to confirm. To enable Microsoft 365 audit log search via Exchange Online PowerShell: Connect to Exchange Online using Connect-ExchangeOnline Run the following PowerShell command: Set-AdminAuditLogConfig -UnifiedAuditLogIngestionEnabled $true
