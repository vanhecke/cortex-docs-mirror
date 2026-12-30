# Azure storage account has a blob container that is publicly accessible misconfiguration detected in

ID: appsec/appsec_azure_34
Severity: High
Tags: cortex-cloud, appsec

Ensure that 'Public access level' is set to Private for blob containers

## Response

Resource: azurerm_storage_container Arguments: container_access_type resource "azurerm_storage_container" "example" { ... + container_access_type = "private" }
