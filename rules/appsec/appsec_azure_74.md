# Azure Data Explorer cluster disk encryption is disabled misconfiguration detected in code

ID: appsec/appsec_azure_74
Severity: Low
Tags: cortex-cloud, appsec

Enabling encryption at rest using a customer-managed key on your Azure Data Explorer cluster provides additional control over the key being used by the encryption at rest. This feature is often applicable to customers with special compliance requirements and requires a Key Vault to managing the keys.

## Response

Resource: azurerm_kusto_cluster Arguments: enable_disk_encryption resource "azurerm_kusto_cluster" "example" { ... + enable_disk_encryption = true }
