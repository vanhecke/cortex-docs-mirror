# MySQL server disables infrastructure encryption misconfiguration detected in code
RuleID: APPSEC_AZURE_96
Sev: LOW
Cat: Storage
Subcat: Encryption
FW: ARM, Bicep, Terraform, Terraform Plan
Prov: AZURE
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-azure-96

## Impact

Enable infrastructure encryption for Azure Database for MySQL servers to have higher level of assurance that the data is secure. When infrastructure encryption is enabled, the data at rest is encrypted twice using FIPS 140-2 compliant Microsoft managed keys.

## How to Fix

Resource: azurerm_mysql_server Arguments: infrastructure_encryption_enabled resource "azurerm_mysql_server" "example" { ... + infrastructure_encryption_enabled = true }
