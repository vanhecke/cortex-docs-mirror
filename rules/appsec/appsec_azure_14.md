# Azure App Service Web app doesn't redirect HTTP to HTTPS misconfiguration detected in code

ID: appsec/appsec_azure_14
Severity: Medium
Tags: cortex-cloud, appsec

Azure Web Apps by default allows sites to run under both HTTP and HTTPS, and can be accessed by anyone using non-secure HTTP links. Non-secure HTTP requests can be restricted and all HTTP requests redirected to the secure HTTPS port. We recommend you enforce HTTPS-only traffic to increase security. This will redirect all non-secure HTTP requests to HTTPS ports. HTTPS uses the SSL/TLS protocol to provide a secure connection, which is both encrypted and authenticated.

## Response

Resource*: azurerm_app_service Argument: https_only resource "azurerm_app_service" "example" { ... + https_only = true }
