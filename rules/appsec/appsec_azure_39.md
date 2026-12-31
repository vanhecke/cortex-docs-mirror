# Azure subscriptions with custom roles does not have minimum permissions misconfiguration detected in
RuleID: APPSEC_AZURE_39
Sev: HIGH
Cat: IAM
Subcat: Overly Permissive
FW: ARM, Bicep, Terraform, Terraform Plan
Prov: AZURE
Tags: cortex-cloud; appsec
src: iac-security/iam/appsec-azure-39

## Impact

Ensure that no custom subscription owner roles are created

## How to Fix

Option 1 Resource: azurerm_role_definition Arguments: actions Option 2 Resource: azurerm_role_definition Arguments: assignable_scopes resource "azurerm_role_definition" "example" { name = "my-custom-role" scope = data.azurerm_subscription.primary.id description = "This is a custom role created via Terraform" permissions { actions = [ - "*" + <selected actions> ] not_actions = [] } assignable_scopes = [ "/" ] } --- resource "azurerm_role_definition" "example" { name = "my-custom-role" scope = data.azurerm_subscription.primary.id description = "This is a custom role created via Terraform" permissions { actions = [ "*" ] not_actions = [] } assignable_scopes = [ + <narrower scopes than subscriptions> - "/" - data.azurerm_subscription.primary.id - resource.azurerm_subscription.primary.id ] }
