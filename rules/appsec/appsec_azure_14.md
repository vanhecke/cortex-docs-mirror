# Azure App Service Web app doesn't redirect HTTP to HTTPS misconfiguration detected in code
RuleID: APPSEC_AZURE_14
Sev: MEDIUM
Cat: Public Exposure
Subcat: APIs
FW: ARM, Bicep, Terraform, Terraform Plan
Prov: AZURE
MappedRule: c6c62207-dbf7-45a1-b809-e1c896eb28fb
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-azure-14

## Impact

Azure Web Apps by default allows sites to run under both HTTP and HTTPS, and can be accessed by anyone using non-secure HTTP links. Non-secure HTTP requests can be restricted and all HTTP requests redirected to the secure HTTPS port. We recommend you enforce HTTPS-only traffic to increase security. This will redirect all non-secure HTTP requests to HTTPS ports. HTTPS uses the SSL/TLS protocol to provide a secure connection, which is both encrypted and authenticated.

## How to Fix

Resource*: azurerm_app_service Argument: https_only resource "azurerm_app_service" "example" { ... + https_only = true }
