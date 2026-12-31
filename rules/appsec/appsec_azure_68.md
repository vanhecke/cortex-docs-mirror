# PostgreSQL server does not disable public network access misconfiguration detected in code
RuleID: APPSEC_AZURE_68
Sev: LOW
Cat: Public Exposure
Subcat: Database Endpoints
FW: ARM, Bicep, Terraform, Terraform Plan
Prov: AZURE
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-azure-68

## Impact

Disabling the public network access property improves security by ensuring your Azure Database for PostgreSQL single servers can only be accessed from a private endpoint. This configuration strictly disables access from any public address space outside of Azure IP range and denies all logins that match IP or virtual network-based firewall rules.

## How to Fix

Resource: azurerm_postgresql_server Arguments: public_network_access_enabled resource "azurerm_postgresql_server" "example" { ... + public_network_access_enabled = false ... }
