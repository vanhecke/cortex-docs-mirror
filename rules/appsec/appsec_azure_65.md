# App service disables detailed error messages misconfiguration detected in code
RuleID: APPSEC_AZURE_65
Sev: LOW
Cat: Public Exposure
Subcat: APIs
FW: ARM, Bicep, Terraform, Terraform Plan
Prov: AZURE
Tags: cortex-cloud; appsec
src: iac-security/logging/appsec-azure-65

## Impact

Detailed error messages provide more information about an error that occurs in your app, such as the error code, the line of code where the error occurred, and a description of the error. This information can be very useful for debugging issues with your app and identifying the root cause of the problem.

## How to Fix

Resource: azurerm_app_service Arguments: detailed_error_messages_enabled resource "azurerm_app_service" "example" { ... + logs { + detailed_error_messages_enabled = true + } ... }
