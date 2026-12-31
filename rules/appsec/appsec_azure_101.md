# Azure Cosmos DB enables public network access misconfiguration detected in code
RuleID: APPSEC_AZURE_101
Sev: LOW
Cat: Public Exposure
Subcat: Database Endpoints
FW: ARM, Bicep, Terraform, Terraform Plan
Prov: AZURE
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-azure-101

## Impact

By ensuring that your Azure Cosmos DB is not public, you can help protect your data from unauthorized access or tampering. Public Azure Cosmos DBs are accessible over the internet, which can make them vulnerable to external threats such as hackers or malware. By making it private, you can help ensure that only authorized users can access the data.

## How to Fix

Resource: azurerm_cosmosdb_account Arguments: public_network_access_enabled resource "azurerm_cosmosdb_account" "db" { ... + public_network_access_enabled = false }
