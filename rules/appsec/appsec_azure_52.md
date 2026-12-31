# MSSQL is not using the latest version of TLS encryption misconfiguration detected in code
RuleID: APPSEC_AZURE_52
Sev: MEDIUM
Cat: Public Exposure
Subcat: Encryption And Protocols
FW: ARM, Bicep, Terraform, Terraform Plan
Prov: AZURE
MappedRule: 72f2c9e3-cbbd-4643-8978-e8319e5087b1
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-azure-52

## Impact

The Transport Layer Security (TLS) protocol secures transmission of data between servers and web browsers over the internet using standard encryption technology. To follow security best practices and the latest PCI compliance standards, enable the latest version of TLS protocol (i.e. TLS 1.2) for all your MSSQL servers.

## How to Fix

Resource: azurerm_mssql_server Arguments: minimum_tls_version resource "azurerm_mssql_server" "examplea" { ... + minimum_tls_version = "1.2" ... }
