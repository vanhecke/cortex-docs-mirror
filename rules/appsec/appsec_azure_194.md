# Azure Event Grid Domain Managed Identity Provider is Disabled misconfiguration detected in code
RuleID: APPSEC_AZURE_194
Sev: MEDIUM
Cat: IAM
Subcat: Authentication Policies
FW: Terraform, Terraform Plan
Prov: AZURE
Tags: cortex-cloud; appsec
src: iac-security/iam/appsec-azure-194

## Impact

Ensure that Managed identity provider is enabled for Azure Event Grid Domain

## How to Fix

Resource: azurerm_eventgrid_domain Arguments: identity resource "azurerm_eventgrid_domain" "example" { name = "example-domain" location = azurerm_resource_group.example.location resource_group_name = azurerm_resource_group.example.name # ... other configurations ... + identity { + type = "SystemAssigned" + } # ... other configurations ... }
