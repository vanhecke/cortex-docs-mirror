# Azure subscriptions with custom roles does not have minimum permissions misconfiguration detected in

ID: appsec/appsec_azure_39
Severity: High
Tags: cortex-cloud, appsec

Ensure that no custom subscription owner roles are created

## Response

Option 1 Resource: azurerm_role_definition Arguments: actions Option 2 Resource: azurerm_role_definition Arguments: assignable_scopes resource "azurerm_role_definition" "example" { name = "my-custom-role" scope = data.azurerm_subscription.primary.id description = "This is a custom role created via Terraform" permissions { actions = [ - "*" + <selected actions> ] not_actions = [] } assignable_scopes = [ "/" ] } --- resource "azurerm_role_definition" "example" { name = "my-custom-role" scope = data.azurerm_subscription.primary.id description = "This is a custom role created via Terraform" permissions { actions = [ "*" ] not_actions = [] } assignable_scopes = [ + <narrower scopes than subscriptions> - "/" - data.azurerm_subscription.primary.id - resource.azurerm_subscription.primary.id ] }
