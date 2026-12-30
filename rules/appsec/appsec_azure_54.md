# MySQL is not using the latest version of TLS encryption misconfiguration detected in code

ID: appsec/appsec_azure_54
Severity: Medium
Tags: cortex-cloud, appsec

The Transport Layer Security (TLS) protocol secures transmission of data between servers and web browsers, over the Internet, using standard encryption technology. To follow security best practices and the latest PCI compliance standards, enable the latest version of TLS protocol (i.e. TLS 1.2) for all your MySQL servers.

## Response

Resource: azurerm_mysql_server Arguments: ssl_minimal_tls_version_enforced resource "azurerm_mysql_server" "examplea" { ... + ssl_minimal_tls_version_enforced = "TLS1_2" }
