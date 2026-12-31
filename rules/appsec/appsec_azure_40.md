# Azure Key Vault Keys does not have expiration date misconfiguration detected in code
RuleID: APPSEC_AZURE_40
Sev: HIGH
Cat: Storage
Subcat: Alerting
FW: ARM, Bicep, Terraform, Terraform Plan
Prov: AZURE
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-azure-40

## Impact

Ensure that the expiration date is set on all keys

## How to Fix

Resource: azurerm_key_vault_key Arguments: expiration_date resource "azurerm_key_vault_key" "generated" { ... + expiration_date = "2020-12-30T20:00:00Z" }
