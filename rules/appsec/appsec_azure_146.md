# Server Parameter 'log_retention' is Set to 'OFF' for PostgreSQL Database Server misconfiguration det
RuleID: APPSEC_AZURE_146
Sev: LOW
Cat: Logging
Subcat: Retention
FW: Terraform, Terraform Plan
Prov: AZURE
Tags: cortex-cloud; appsec
src: iac-security/logging/appsec-azure-146

## Impact

Ensure server parameter 'log_retention' is set to 'ON' for PostgreSQL Database Server

## How to Fix

Resource: azurerm_postgresql_configuration Arguments: name, value resource "azurerm_postgresql_configuration" "example" { name = "log_retention" server_id = azurerm_postgresql_server.example.id + value = "on" }
