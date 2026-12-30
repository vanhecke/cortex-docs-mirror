# Azure PostgreSQL database server with log connections parameter disabled misconfiguration detected i

ID: appsec/appsec_azure_31
Severity: Low
Tags: cortex-cloud, appsec

Enabling log_connections allows a PostgreSQL Database to log attempted connections to the server in addition to logging the successful completion of client authentication. Log data can be used to identify, troubleshoot, repair configuration errors, and identify sub-optimal performance issues. We recommend you set log_connections to On for PostgreSQL Server Databases.

## Response

Resource: azurerm_postgresql_configuration Arguments: name + value resource "azurerm_postgresql_configuration" "example" { - name = "log_connections" - resource_group_name = data.azurerm_resource_group.example.name - server_name = azurerm_postgresql_server.example.name - value = "off" }
