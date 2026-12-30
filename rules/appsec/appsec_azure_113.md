# SQL Server is enabled for public network access misconfiguration detected in code

ID: appsec/appsec_azure_113
Severity: Low
Tags: cortex-cloud, appsec

By ensuring that your SQL server is not public, you can help protect your data from unauthorized access or tampering. Public SQL servers are accessible over the internet, which can make them vulnerable to external threats such as hackers or malware. By making it private, you can help ensure that only authorized users can access the data.

## Response

Resource: azurerm_mssql_server Arguments: public_network_access_enabled resource "azurerm_mssql_server" "example" { ... + public_network_access_enabled = false }
