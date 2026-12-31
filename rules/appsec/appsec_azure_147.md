# Azure PostgreSQL does not use the latest version of TLS encryption misconfiguration detected in code
RuleID: APPSEC_AZURE_147
Sev: LOW
Cat: Public Exposure
Subcat: Encryption And Protocols
FW: Terraform
Prov: AZURE
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-azure-147

## Impact

The Transport Layer Security (TLS) protocol secures transmission of data between servers and web browsers, over the Internet, using standard encryption technology. To follow security best practices and the latest PCI compliance standards, enable the latest version of TLS protocol (i.e. TLS 1.2) for all your PostgreSQL servers.

## How to Fix

Resource: azurerm_postgresql_server Arguments: ssl_minimal_tls_version_enforced resource "azurerm_postgresql_server" "pass" { name = "fail" public_network_access_enabled = true ssl_enforcement_enabled = true ssl_minimal_tls_version_enforced = "TLS1_2" }
