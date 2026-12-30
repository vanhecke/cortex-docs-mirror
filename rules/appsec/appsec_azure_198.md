# Azure CDN Endpoint Custom domains is not configured with HTTPS misconfiguration detected in code

ID: appsec/appsec_azure_198
Severity: Medium
Tags: cortex-cloud, appsec

This policy identifies Azure CDN Endpoint Custom domains which has not configured with HTTPS. Enabling HTTPS would allow sensitive data to be delivered securely via TLS/SSL encryption when it is sent across the internet. It is recommended to enable HTTPS in Azure CDN Endpoint Custom domains which will provide additional security and protects your web applications from attacks.

## Response

Resource: azurerm_cdn_endpoint Arguments: is_https_allowed resource "azurerm_cdn_endpoint" "example" { name = "example-cdn-endpoint" # ... other configurations ... + is_https_allowed = true # ... other configurations ... }
