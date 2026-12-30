# Azure CDN Using Outdated TLS Encryption misconfiguration detected in code

ID: appsec/appsec_azure_200
Severity: Medium
Tags: cortex-cloud, appsec

Ensure the Azure CDN endpoint is using the latest version of TLS encryption

## Response

Resource: azurerm_cdn_endpoint_custom_domain Arguments: cdn_managed_https or user_managed_https resource "azurerm_cdn_endpoint_custom_domain" "example" { name = "example-cdn-custom-domain" # ... other configurations ... cdn_managed_https { # ... other configurations ... + tls_version = "TLS12" # ... other configurations ... } # or user_managed_https { # ... other configurations ... + tls_version = "TLS12" # ... other configurations ... } # ... other configurations ... }
