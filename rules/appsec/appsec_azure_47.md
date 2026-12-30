# Azure MariaDB database server with SSL connection disabled misconfiguration detected in code

ID: appsec/appsec_azure_47
Severity: Low
Tags: cortex-cloud, appsec

Azure Database for MariaDB supports connecting your Azure Database for MariaDB server to client applications using Secure Sockets Layer (SSL). Enforcing SSL connections between your database server and your client applications helps protect against 'man in the middle' attacks by encrypting the data stream between the server and your application. This configuration enforces that SSL is always enabled for accessing your database server.

## Response

Resource: azurerm_mariadb_server Arguments: ssl_enforcement_enabled resource "azurerm_mariadb_server" "example" { ... + ssl_enforcement_enabled = true }
