# Ensure modern authentication for Exchange Online is enabled
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000320
FType: Ensure modern authentication for Exchange Online is is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/ensure-modern-authentication-for-exchange-online-is-enabled

## Description

Ensure modern authentication for Exchange Online is enabled, Enhances security by requiring modern authentication for Exchange Online access. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: To enable modern authentication, use the Exchange Online PowerShell Module: Run the Microsoft Exchange Online PowerShell Module. Connect to Exchange Online using Connect-ExchangeOnline. Run the following PowerShell command: Set-OrganizationConfig -OAuth2ClientProfileEnabled $True
