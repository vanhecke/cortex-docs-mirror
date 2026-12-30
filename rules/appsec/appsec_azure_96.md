# MySQL server disables infrastructure encryption misconfiguration detected in code

ID: appsec/appsec_azure_96
Severity: Low
Tags: cortex-cloud, appsec

Enable infrastructure encryption for Azure Database for MySQL servers to have higher level of assurance that the data is secure. When infrastructure encryption is enabled, the data at rest is encrypted twice using FIPS 140-2 compliant Microsoft managed keys.

## Response

Resource: azurerm_mysql_server Arguments: infrastructure_encryption_enabled resource "azurerm_mysql_server" "example" { ... + infrastructure_encryption_enabled = true }
