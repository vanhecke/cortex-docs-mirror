# Azure Cognitive Search Without Managed Identities misconfiguration detected in code
RuleID: APPSEC_AZURE_207
Sev: MEDIUM
Cat: IAM
Subcat: Authentication Policies
FW: Terraform, Terraform Plan
Prov: AZURE
Tags: cortex-cloud; appsec
src: iac-security/iam/appsec-azure-207

## Impact

Ensure Azure Cognitive Search service uses managed identities to access Azure resources

## How to Fix

Resource: azurerm_search_service Arguments: identity resource "azurerm_search_service" "example" { name = "example-search-service" # ... other configurations ... + identity { + type = "SystemAssigned" + } # ... other configurations ... }
