# Azure SQL Servers Firewall rule allow ingress access from 0.0.0.0/0 misconfiguration detected in cod
RuleID: APPSEC_AZURE_11
Sev: HIGH
Cat: Public Exposure
Subcat: Sensitive Ports
FW: ARM, Bicep, Terraform, Terraform Plan
Prov: AZURE
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-azure-11

## Impact

Ensure no SQL Databases allow ingress from 0.0.0.0/0 (ANY IP)

## How to Fix

Resource: azurerm_mariadb_firewall_rule azurerm_sql_firewall_rule azurerm_postgresql_firewall_rule azurerm_mysql_firewall_rule Arguments: start_ip_address resource "azurerm_mysql_firewall_rule" "example" { ... - start_ip_address = "0.0.0.0" - end_ip_address = "255.255.255.255" }
