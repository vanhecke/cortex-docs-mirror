# Azure SQL Servers Firewall rule allow ingress access from 0.0.0.0/0 misconfiguration detected in cod

ID: appsec/appsec_azure_11
Severity: High
Tags: cortex-cloud, appsec

Ensure no SQL Databases allow ingress from 0.0.0.0/0 (ANY IP)

## Response

Resource: azurerm_mariadb_firewall_rule azurerm_sql_firewall_rule azurerm_postgresql_firewall_rule azurerm_mysql_firewall_rule Arguments: start_ip_address resource "azurerm_mysql_firewall_rule" "example" { ... - start_ip_address = "0.0.0.0" - end_ip_address = "255.255.255.255" }
