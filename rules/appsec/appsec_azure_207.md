# Azure Cognitive Search Without Managed Identities misconfiguration detected in code

ID: appsec/appsec_azure_207
Severity: Medium
Tags: cortex-cloud, appsec

Ensure Azure Cognitive Search service uses managed identities to access Azure resources

## Response

Resource: azurerm_search_service Arguments: identity resource "azurerm_search_service" "example" { name = "example-search-service" # ... other configurations ... + identity { + type = "SystemAssigned" + } # ... other configurations ... }
