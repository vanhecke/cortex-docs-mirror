# Azure Automation account variables are not encrypted misconfiguration detected in code

ID: appsec/appsec_azure_73
Severity: Low
Tags: cortex-cloud, appsec

If you have Automation Account Variables storing sensitive data that are not already encrypted, then you will need to delete them and recreate them as encrypted variables.

## Response

Resource: azurerm_automation_variable_int Arguments: encrypted resource "azurerm_automation_variable_int" "example" { ... + encrypted = true }
