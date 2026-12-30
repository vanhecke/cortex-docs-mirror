# App services do not use Azure files misconfiguration detected in code

ID: appsec/appsec_azure_88
Severity: Low
Tags: cortex-cloud, appsec

The content directory of an app service should be located on an Azure file share. The storage account information for the file share must be provided before any publishing activity.

## Response

Resource: azurerm_app_service Arguments: storage_account.type resource "azurerm_app_service" "example" { ... + storage_account { name = "test_name" + type = "AzureFiles" ... } }
