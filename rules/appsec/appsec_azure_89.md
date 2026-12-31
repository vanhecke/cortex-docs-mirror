# Azure cache for Redis has public network access enabled misconfiguration detected in code
RuleID: APPSEC_AZURE_89
Sev: LOW
Cat: Public Exposure
Subcat: Database Endpoints
FW: ARM, Bicep, Terraform, Terraform Plan
Prov: AZURE
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-azure-89

## Impact

By ensuring that your Azure cache for Redis is not public, you can help protect your data from unauthorized access or tampering. Public cache for Redis are accessible over the internet, which can make them vulnerable to external threats such as hackers or malware. By making it private, you can help ensure that only authorized users can access the data.

## How to Fix

Resource: azurerm_redis_cache Arguments: public_network_access_enabled resource "azurerm_redis_cache" "example" { ... + public_network_access_enabled = false ... } }
