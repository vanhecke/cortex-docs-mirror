# Azure PostgreSQL database server with SSL connection disabled misconfiguration detected in code

ID: appsec/appsec_azure_29
Severity: Low
Tags: cortex-cloud, appsec

SSL connectivity provides a new layer of security by connecting a database server to client applications using a Secure Sockets Layer (SSL). Enforcing SSL connections between a database server and client applications helps protect against man-in-the-middle attacks. This is achieved by encrypting the data stream between the server and application. We recommend you set Enforce SSL connection to** Enable** on PostgreSQL Server databases.

## Response

Resource: azurerm_postgresql_server Arguments: ssl_enforcement_enabled resource "azurerm_postgresql_server" "example" { ... + ssl_enforcement_enabled = true }
