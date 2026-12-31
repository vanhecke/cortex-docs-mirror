# Azure App Services FTP deployment is All allowed misconfiguration detected in code
RuleID: APPSEC_AZURE_78
Sev: LOW
Cat: Public Exposure
Subcat: APIs
FW: ARM, Bicep, Terraform, Terraform Plan
Prov: AZURE
MappedRule: cd13ceb9-5139-4bf3-b722-0d6be1d36627
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-azure-78

## Impact

FTPS (Secure FTP) is used to enhance security for Azure web application using App Service as it adds an extra layer of security to the FTP protocol, and help you to comply with the industry standards and regulations. For enhanced security, it is highly advices to use FTP over TLS/SSL only. You can also disable both FTP and FTPS if you don't use FTP deployment.

## How to Fix

Resource: azurerm_app_service Arguments: ftps_state - (Optional) State of FTP / FTPS service for this App Service. Possible values include: AllAllowed, FtpsOnly and Disabled. resource "azurerm_app_service" "example" { ... + ftps_state = "FtpsOnly" } ", }
