# MSSQL is not using the latest version of TLS encryption misconfiguration detected in code

ID: appsec/appsec_azure_52
Severity: Medium
Tags: cortex-cloud, appsec

The Transport Layer Security (TLS) protocol secures transmission of data between servers and web browsers over the internet using standard encryption technology. To follow security best practices and the latest PCI compliance standards, enable the latest version of TLS protocol (i.e. TLS 1.2) for all your MSSQL servers.

## Response

Resource: azurerm_mssql_server Arguments: minimum_tls_version resource "azurerm_mssql_server" "examplea" { ... + minimum_tls_version = "1.2" ... }
