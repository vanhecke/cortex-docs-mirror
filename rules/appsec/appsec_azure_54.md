# MySQL is not using the latest version of TLS encryption misconfiguration detected in code
RuleID: APPSEC_AZURE_54
Sev: MEDIUM
Cat: Public Exposure
Subcat: Encryption And Protocols
FW: ARM, Bicep, Terraform, Terraform Plan
Prov: AZURE
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-azure-54

## Impact

The Transport Layer Security (TLS) protocol secures transmission of data between servers and web browsers, over the Internet, using standard encryption technology. To follow security best practices and the latest PCI compliance standards, enable the latest version of TLS protocol (i.e. TLS 1.2) for all your MySQL servers.

## How to Fix

Resource: azurerm_mysql_server Arguments: ssl_minimal_tls_version_enforced resource "azurerm_mysql_server" "examplea" { ... + ssl_minimal_tls_version_enforced = "TLS1_2" }
