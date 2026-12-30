# Azure Key Vault Keys does not have expiration date misconfiguration detected in code

ID: appsec/appsec_azure_40
Severity: High
Tags: cortex-cloud, appsec

Ensure that the expiration date is set on all keys

## Response

Resource: azurerm_key_vault_key Arguments: expiration_date resource "azurerm_key_vault_key" "generated" { ... + expiration_date = "2020-12-30T20:00:00Z" }
