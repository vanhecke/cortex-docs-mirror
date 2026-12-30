# Server Parameter 'log_retention' is Set to 'OFF' for PostgreSQL Database Server misconfiguration det

ID: appsec/appsec_azure_146
Severity: Low
Tags: cortex-cloud, appsec

Ensure server parameter 'log_retention' is set to 'ON' for PostgreSQL Database Server

## Response

Resource: azurerm_postgresql_configuration Arguments: name, value resource "azurerm_postgresql_configuration" "example" { name = "log_retention" server_id = azurerm_postgresql_server.example.id + value = "on" }
