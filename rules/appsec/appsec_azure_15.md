# Azure App Service Web app doesn't use latest TLS version misconfiguration detected in code
RuleID: APPSEC_AZURE_15
Sev: LOW
Cat: Public Exposure
Subcat: Encryption And Protocols
FW: ARM, Bicep, Terraform, Terraform Plan
Prov: AZURE
MappedRule: f56bc36e-d357-46e2-a9d6-f451f17076fe
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-azure-15

## Impact

The Transport Layer Security (TLS) protocol secures transmission of data over the internet using standard encryption technology. Encryption should be set with the latest version of TLS. App service allows TLS 1.2 by default, which is the recommended TLS level by industry standards, for example, PCI DSS. App service currently allows the web app to set TLS versions 1.0, 1.1 and 1.2. For secure web app connections it is highly recommended to only use the latest TLS 1.2 version.

## How to Fix

Resource: azurerm_app_service Arguments: min_tls_version resource "azurerm_app_service" "example" { ... - min_tls_version = <version> } }
