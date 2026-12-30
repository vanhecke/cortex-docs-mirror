# Azure App Service Web app client certificate is disabled misconfiguration detected in code

ID: appsec/appsec_azure_17
Severity: Low
Tags: cortex-cloud, appsec

Client certificates allow the Web App to require a certificate for incoming requests. Only clients that have a valid certificate will be able to reach the app. The TLS mutual authentication technique in enterprise environments ensures the authenticity of clients to the server. If incoming client certificates are enabled only an authenticated client with valid certificates can access the app.

## Response

Resource: azurerm_app_service Arguments: client_cert_enabled resource "azurerm_app_service" "example" { ... + client_cert_enabled = true }
