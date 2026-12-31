# Azure CDN Endpoint Custom domains is not configured with HTTPS misconfiguration detected in code
RuleID: APPSEC_AZURE_198
Sev: MEDIUM
Cat: Public Exposure
Subcat: APIs
FW: Terraform, Terraform Plan
Prov: AZURE
MappedRule: 037748a3-155b-4fca-b286-5fa6a4f07dc9
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-azure-198

## Impact

This policy identifies Azure CDN Endpoint Custom domains which has not configured with HTTPS. Enabling HTTPS would allow sensitive data to be delivered securely via TLS/SSL encryption when it is sent across the internet. It is recommended to enable HTTPS in Azure CDN Endpoint Custom domains which will provide additional security and protects your web applications from attacks.

## How to Fix

Resource: azurerm_cdn_endpoint Arguments: is_https_allowed resource "azurerm_cdn_endpoint" "example" { name = "example-cdn-endpoint" # ... other configurations ... + is_https_allowed = true # ... other configurations ... }
