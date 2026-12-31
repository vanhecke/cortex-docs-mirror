# Data Explorer Not Using Managed Identities misconfiguration detected in code
RuleID: APPSEC_AZURE_181
Sev: MEDIUM
Cat: IAM
Subcat: Authentication Policies
FW: Terraform, Terraform Plan
Prov: AZURE
Tags: cortex-cloud; appsec
src: iac-security/iam/appsec-azure-181

## Impact

Azure Data Explorer (or Kusto) is a fast and scalable data analytics service that makes it simple and cost-effective to explore and analyze all of your data. To ensure secure access to other Azure services, it's best practice to use managed identities, which offer a secure, Azure AD integrated method of authenticating to Azure services. This rule checks that the Azure Data Explorer (Kusto) clusters are configured to use managed identities for secure access.

## How to Fix

Resource: azurerm_kusto_cluster Argument: identity/[0]/type resource "azurerm_kusto_cluster" "example" { name = "example-cluster" location = azurerm_resource_group.example.location resource_group_name = azurerm_resource_group.example.name # ... other configurations ... + identity { + type = "SystemAssigned" // Use managed identity + } }
