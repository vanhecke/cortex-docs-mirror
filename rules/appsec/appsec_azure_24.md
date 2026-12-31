# Azure SQL Server audit log retention is not greater than 90 days misconfiguration detected in code
RuleID: APPSEC_AZURE_24
Sev: HIGH
Cat: Logging
Subcat: Retention
FW: ARM, Bicep, Terraform, Terraform Plan
Prov: AZURE
Tags: cortex-cloud; appsec
src: iac-security/logging/appsec-azure-24

## Impact

Audit Logs can be used to check for anomalies and give insight into suspected breaches or misuse of information and access. We recommend you configure SQL server audit retention to be greater than 90 days.

## How to Fix

Resource: azurerm_sql_server, azurerm_mssql_server Arguments: retention_in_days* resource "azurerm_sql_server" "example" { ... extended_auditing_policy { storage_endpoint = azurerm_storage_account.example.primary_blob_endpoint storage_account_access_key = azurerm_storage_account.example.primary_access_key storage_account_access_key_is_secondary = true + retention_in_days = <90 or greater> } }
