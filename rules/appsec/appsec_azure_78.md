# Azure App Services FTP deployment is All allowed misconfiguration detected in code

ID: appsec/appsec_azure_78
Severity: Low
Tags: cortex-cloud, appsec

FTPS (Secure FTP) is used to enhance security for Azure web application using App Service as it adds an extra layer of security to the FTP protocol, and help you to comply with the industry standards and regulations. For enhanced security, it is highly advices to use FTP over TLS/SSL only. You can also disable both FTP and FTPS if you don't use FTP deployment.

## Response

Resource: azurerm_app_service Arguments: ftps_state - (Optional) State of FTP / FTPS service for this App Service. Possible values include: AllAllowed, FtpsOnly and Disabled. resource "azurerm_app_service" "example" { ... + ftps_state = "FtpsOnly" } ", }
