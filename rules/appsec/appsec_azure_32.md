# Azure PostgreSQL database server with connection throttling parameter is disabled misconfiguration d
RuleID: APPSEC_AZURE_32
Sev: LOW
Cat: Public Exposure
Subcat: Database Endpoints
FW: ARM, Bicep, Terraform, Terraform Plan
Prov: AZURE
MappedRule: 950cc0a0-9c03-457e-965b-9008af4d73c7
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-azure-32

## Impact

Enabling connection_throttling allows the PostgreSQL Database to set the verbosity of logged messages. It generates query and error logs with respect to concurrent connections that could lead to a successful Denial of Service (DoS) attack by exhausting connection resources. A system can also fail or be degraded by an overload of legitimate users. Query and error logs can be used to identify, troubleshoot, repair configuration errors, and address sub-optimal performance issues. We recommend you set connection_throttling to On for PostgreSQL Server Databases.

## How to Fix

Resource: azurerm_postgresql_configuration Arguments: name + value resource "azurerm_postgresql_configuration" "example" { - name = "connection_throttling" - resource_group_name = data.azurerm_resource_group.example.name - server_name = azurerm_postgresql_server.example.name - value = "off" }
