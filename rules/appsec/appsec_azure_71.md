# Azure App Service Web app doesn't have a Managed Service Identity misconfiguration detected in code

ID: appsec/appsec_azure_71
Severity: Low
Tags: cortex-cloud, appsec

Managed service identity in App Service makes the app more secure by eliminating secrets from the app, such as credentials in the connection strings. When registering with Azure Active Directory in the app service, the app will connect to other Azure services securely without the need of username and passwords.

## Response

Resource: azurerm_app_service Arguments: identity.type resource "azurerm_app_service" "example" { ... + identity { + type = "SystemAssigned" } }
