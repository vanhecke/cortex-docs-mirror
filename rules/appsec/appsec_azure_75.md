# Azure Data Explorer cluster double encryption is disabled misconfiguration detected in code

ID: appsec/appsec_azure_75
Severity: Low
Tags: cortex-cloud, appsec

Enabling double encryption helps protect and safeguard your data to meet your organizational security and compliance commitments. When double encryption has been enabled, data in the storage account is encrypted twice, once at the service level and once at the infrastructure level, using two different encryption algorithms and two different keys.

## Response

Resource: azurerm_kusto_cluster Arguments: double_encryption_enabled resource "azurerm_kusto_cluster" "example" { ... + double_encryption_enabled = true }
