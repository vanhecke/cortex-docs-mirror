# Azure App Service Web app doesn't have a Managed Service Identity misconfiguration detected in code
RuleID: APPSEC_AZURE_71
Sev: LOW
Cat: IAM
Subcat: Authentication Policies
FW: ARM, Bicep, Terraform, Terraform Plan
Prov: AZURE
MappedRule: b6caba6b-cdb1-4db5-8045-9d0354a602de
Tags: cortex-cloud; appsec
src: iac-security/iam/appsec-azure-71

## Impact

Managed service identity in App Service makes the app more secure by eliminating secrets from the app, such as credentials in the connection strings. When registering with Azure Active Directory in the app service, the app will connect to other Azure services securely without the need of username and passwords.

## How to Fix

Resource: azurerm_app_service Arguments: identity.type resource "azurerm_app_service" "example" { ... + identity { + type = "SystemAssigned" } }
