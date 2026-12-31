# Azure Key Vault secrets does not have expiration date misconfiguration detected in code
RuleID: APPSEC_AZURE_41
Sev: HIGH
Cat: Storage
Subcat: Alerting
FW: ARM, Bicep, Terraform, Terraform Plan
Prov: AZURE
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-azure-41

## Impact

Ensure that the expiration date is set on all secrets

## How to Fix

Resource: azurerm_key_vault_secret Arguments: expiration_date resource "azurerm_key_vault_secret" "example" { ... + expiration_date = "2020-12-30T20:00:00Z" }
