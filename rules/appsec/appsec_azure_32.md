# Azure PostgreSQL database server with connection throttling parameter is disabled misconfiguration d

ID: appsec/appsec_azure_32
Severity: Low
Tags: cortex-cloud, appsec

Enabling connection_throttling allows the PostgreSQL Database to set the verbosity of logged messages. It generates query and error logs with respect to concurrent connections that could lead to a successful Denial of Service (DoS) attack by exhausting connection resources. A system can also fail or be degraded by an overload of legitimate users. Query and error logs can be used to identify, troubleshoot, repair configuration errors, and address sub-optimal performance issues. We recommend you set connection_throttling to On for PostgreSQL Server Databases.

## Response

Resource: azurerm_postgresql_configuration Arguments: name + value resource "azurerm_postgresql_configuration" "example" { - name = "connection_throttling" - resource_group_name = data.azurerm_resource_group.example.name - server_name = azurerm_postgresql_server.example.name - value = "off" }
