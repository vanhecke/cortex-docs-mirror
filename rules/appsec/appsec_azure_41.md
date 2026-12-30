# Azure Key Vault secrets does not have expiration date misconfiguration detected in code

ID: appsec/appsec_azure_41
Severity: High
Tags: cortex-cloud, appsec

Ensure that the expiration date is set on all secrets

## Response

Resource: azurerm_key_vault_secret Arguments: expiration_date resource "azurerm_key_vault_secret" "example" { ... + expiration_date = "2020-12-30T20:00:00Z" }
