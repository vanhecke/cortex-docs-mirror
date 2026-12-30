# App Configuration Without Purge Protection Enabled misconfiguration detected in code

ID: appsec/appsec_azure_187
Severity: Medium
Tags: cortex-cloud, appsec

Purge protection safeguards configuration stores from the irrecoverable, accidental purge of a deleted key. When enabled, a deleted key can't be permanently deleted until the protection is disabled. This rule ensures that Azure App Configuration has purge protection enabled to prevent accidental loss of important configuration keys.

## Response

Resource: azurerm_app_configuration Arguments: purge_protection_enabled resource "azurerm_app_configuration" "example" { name = "example-app-configuration" location = azurerm_resource_group.example.location resource_group_name = azurerm_resource_group.example.name # ... other configurations ... + purge_protection_enabled = true // Enable purge protection }
