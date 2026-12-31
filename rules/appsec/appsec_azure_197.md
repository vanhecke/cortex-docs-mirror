# Azure CDN Doesn't Disable HTTP Endpoint misconfiguration detected in code
RuleID: APPSEC_AZURE_197
Sev: MEDIUM
Cat: Public Exposure
Subcat: APIs
FW: Terraform, Terraform Plan
Prov: AZURE
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-azure-197

## Impact

Ensure the Azure CDN disables the HTTP endpoint

## How to Fix

Resource: azurerm_cdn_endpoint Arguments: is_http_allowed resource "azurerm_cdn_endpoint" "example" { name = "example-cdn-endpoint" # ... other configurations ... + is_http_allowed = false # ... other configurations ... }
