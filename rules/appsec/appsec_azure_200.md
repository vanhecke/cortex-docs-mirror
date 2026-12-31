# Azure CDN Using Outdated TLS Encryption misconfiguration detected in code
RuleID: APPSEC_AZURE_200
Sev: MEDIUM
Cat: Public Exposure
Subcat: Encryption And Protocols
FW: Terraform, Terraform Plan
Prov: AZURE
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-azure-200

## Impact

Ensure the Azure CDN endpoint is using the latest version of TLS encryption

## How to Fix

Resource: azurerm_cdn_endpoint_custom_domain Arguments: cdn_managed_https or user_managed_https resource "azurerm_cdn_endpoint_custom_domain" "example" { name = "example-cdn-custom-domain" # ... other configurations ... cdn_managed_https { # ... other configurations ... + tls_version = "TLS12" # ... other configurations ... } # or user_managed_https { # ... other configurations ... + tls_version = "TLS12" # ... other configurations ... } # ... other configurations ... }
