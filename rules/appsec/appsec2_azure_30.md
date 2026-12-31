# Azure Container Instance not configured with the managed identity misconfiguration detected in code
RuleID: APPSEC2_AZURE_30
Sev: LOW
Cat: IAM
Subcat: Authentication Policies
FW: Terraform, Terraform Plan
Prov: AZURE
MappedRule: f5bc9117-ddad-4242-a4cd-62f59cde8375
Tags: cortex-cloud; appsec
src: iac-security/iam/appsec2-azure-30

## Impact

This rule checks that the Azure Container Registry (ACR) has HTTPS (Hypertext Transfer Protocol Secure) enabled for its webhook. It's crucial for security reasons as enabling HTTPS ensures that the data transferred between the ACR and the webhook endpoint is encrypted and secure. Without HTTPS, the data could potentially be intercepted and exploited by malicious actors, leading to sensitive information leaks or breaches.

## How to Fix

Resource: azurerm_container_registry_webhook Arguments: service_uri To fix the issue, you have to configure your Azure Container Registry (ACR) to use HTTPS for webhook communications. This involves declaring it within your respective provider section or alternatively within the resource. You can ensure this with the service_uri attribute: This code is secure because it ensures that HTTPS is used to communicate with the webhook's service_uri, which is a requirement for modern web services. This ensures your ACR webhook communications are encrypted and secure against potential man-in-the-middle (MITM) attacks. resource "azurerm_container_registry_webhook" "example" { name = "example-acrwebhook" location = azurerm_resource_group.example.location resource_group_name = azurerm_resource_group.example.name registry_name = azurerm_container_registry.example.name service_uri = "https://example.com/api/webhook" ... }
