# Azure Spring Cloud API Portal is not enabled for HTTPS misconfiguration detected in code
RuleID: APPSEC_AZURE_161
Sev: LOW
Cat: Public Exposure
Subcat: APIs
FW: Terraform
Prov: AZURE
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-azure-161

## Impact

Enabling HTTPS for your Azure Spring Cloud API Portal can help improve the security of your API portal. HTTPS is a secure protocol that encrypts data in transit, and using it can help prevent attackers from intercepting and reading your data.

## How to Fix

Resources: azurerm_spring_cloud_api_portal Attribute: https_only_enabled resource "azurerm_spring_cloud_api_portal" "pass" { name = "default" spring_cloud_service_id = azurerm_spring_cloud_service.example.id gateway_ids = [azurerm_spring_cloud_gateway.example.id] https_only_enabled = true public_network_access_enabled = true instance_count = 1 sso { client_id = "test" client_secret = "secret" issuer_uri = "https://www.example.com/issueToken" scope = ["read"] } }
