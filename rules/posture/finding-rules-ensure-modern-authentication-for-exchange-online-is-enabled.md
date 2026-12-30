# Ensure modern authentication for Exchange Online is enabled

ID: posture/finding-rules-ensure-modern-authentication-for-exchange-online-is-enabled
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Ensure modern authentication for Exchange Online is enabled, Enhances security by requiring modern authentication for Exchange Online access. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: To enable modern authentication, use the Exchange Online PowerShell Module: Run the Microsoft Exchange Online PowerShell Module. Connect to Exchange Online using Connect-ExchangeOnline. Run the following PowerShell command: Set-OrganizationConfig -OAuth2ClientProfileEnabled $True
