# Azure Function App doesn't redirect HTTP to HTTPS misconfiguration detected in code

ID: appsec/appsec_azure_70
Severity: Medium
Tags: cortex-cloud, appsec

By ensuring that function apps are only accessible over HTTPS, you can help to protect the data transmitted to and from your app from being accessed or modified by unauthorized parties. This can help to improve the security of your app and protect it from potential threats such as man-in-the-middle attacks or data breaches.

## Response

Resource: azurerm_app_service Arguments: https_only resource "azurerm_app_service" "example" { ... + https_only = true }
