# Azure MySQL Database Server SSL connection is disabled misconfiguration detected in code

ID: appsec/appsec_azure_28
Severity: Low
Tags: cortex-cloud, appsec

SSL connectivity provides a new layer of security by connecting a database server to client applications using Secure Sockets Layer (SSL). Enforcing SSL connections between a database server and client applications helps protect against man-in-the-middle attacks. This is achieved by encrypting the data stream between the server and application. We recommend you set Enforce SSL connection to Enable on MYSQL Server databases.

## Response

Resource: azurerm_mysql_server Arguments: ssl_enforcement_enabled resource "azurerm_mysql_server" "example" { ... + ssl_enforcement_enabled = true }
