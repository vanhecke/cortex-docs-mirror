# Azure Event Grid Domain Local Authentication Enabled misconfiguration detected in code
RuleID: APPSEC_AZURE_195
Sev: MEDIUM
Cat: IAM
Subcat: Authentication Policies
FW: Terraform, Terraform Plan
Prov: AZURE
Tags: cortex-cloud; appsec
src: iac-security/iam/appsec-azure-195

## Impact

Ensure that Azure Event Grid Domain local Authentication is disabled

## How to Fix

Resource: azurerm_eventgrid_domain Arguments: local_auth_enabled resource "azurerm_eventgrid_domain" "example" { name = "example-domain" location = azurerm_resource_group.example.location resource_group_name = azurerm_resource_group.example.name # ... other configurations ... + local_auth_enabled = false # ... other configurations ... }
