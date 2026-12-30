# Azure CDN Doesn't Disable HTTP Endpoint misconfiguration detected in code

ID: appsec/appsec_azure_197
Severity: Medium
Tags: cortex-cloud, appsec

Ensure the Azure CDN disables the HTTP endpoint

## Response

Resource: azurerm_cdn_endpoint Arguments: is_http_allowed resource "azurerm_cdn_endpoint" "example" { name = "example-cdn-endpoint" # ... other configurations ... + is_http_allowed = false # ... other configurations ... }
