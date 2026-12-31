# Azure MySQL Database Server SSL connection is disabled misconfiguration detected in code
RuleID: APPSEC_AZURE_28
Sev: LOW
Cat: Public Exposure
Subcat: Encryption And Protocols
FW: ARM, Bicep, Terraform, Terraform Plan
Prov: AZURE
MappedRule: cf375c15-dee3-46a7-8b2e-def63bf0a473
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-azure-28

## Impact

SSL connectivity provides a new layer of security by connecting a database server to client applications using Secure Sockets Layer (SSL). Enforcing SSL connections between a database server and client applications helps protect against man-in-the-middle attacks. This is achieved by encrypting the data stream between the server and application. We recommend you set Enforce SSL connection to Enable on MYSQL Server databases.

## How to Fix

Resource: azurerm_mysql_server Arguments: ssl_enforcement_enabled resource "azurerm_mysql_server" "example" { ... + ssl_enforcement_enabled = true }
