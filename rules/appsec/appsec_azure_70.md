# Azure Function App doesn't redirect HTTP to HTTPS misconfiguration detected in code
RuleID: APPSEC_AZURE_70
Sev: MEDIUM
Cat: Public Exposure
Subcat: APIs
FW: ARM, Bicep, Terraform, Terraform Plan
Prov: AZURE
MappedRule: 82d945cb-49c0-4163-89ef-7ac3c194d4cb
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-azure-70

## Impact

By ensuring that function apps are only accessible over HTTPS, you can help to protect the data transmitted to and from your app from being accessed or modified by unauthorized parties. This can help to improve the security of your app and protect it from potential threats such as man-in-the-middle attacks or data breaches.

## How to Fix

Resource: azurerm_app_service Arguments: https_only resource "azurerm_app_service" "example" { ... + https_only = true }
