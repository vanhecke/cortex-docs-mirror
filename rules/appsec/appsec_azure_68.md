# PostgreSQL server does not disable public network access misconfiguration detected in code

ID: appsec/appsec_azure_68
Severity: Low
Tags: cortex-cloud, appsec

Disabling the public network access property improves security by ensuring your Azure Database for PostgreSQL single servers can only be accessed from a private endpoint. This configuration strictly disables access from any public address space outside of Azure IP range and denies all logins that match IP or virtual network-based firewall rules.

## Response

Resource: azurerm_postgresql_server Arguments: public_network_access_enabled resource "azurerm_postgresql_server" "example" { ... + public_network_access_enabled = false ... }
