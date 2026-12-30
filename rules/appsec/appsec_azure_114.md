# Key vault secrets do not have content_type set misconfiguration detected in code

ID: appsec/appsec_azure_114
Severity: Low
Tags: cortex-cloud, appsec

Azure Key Vault is a service for Secrets management to securely store and control access to tokens, passwords, certificates, API keys, and other secrets. A content type tag helps identify whether a secret is a password, connection string, etc. Different secrets have different rotation requirements. Content type tag should be set on secrets.

## Response

Resource: azurerm_key_vault Arguments: content_type - (Optional) Specifies the content type for the Key Vault Secret. resource "azurerm_key_vault" "example" { name = "examplekeyvault" location = azurerm_resource_group.example.location resource_group_name = azurerm_resource_group.example.name tenant_id = data.azurerm_client_config.current.tenant_id sku_name = "premium" soft_delete_retention_days = 7 + content_type = "text/plain" }
