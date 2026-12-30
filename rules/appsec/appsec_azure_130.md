# PostgreSQL server does not enable infrastructure encryption misconfiguration detected in code

ID: appsec/appsec_azure_130
Severity: Low
Tags: cortex-cloud, appsec

Enable infrastructure encryption for Azure Database for PostgreSQL servers to have higher level of assurance that the data is secure. When infrastructure encryption is enabled, the data at rest is encrypted twice using FIPS 140-2 compliant Microsoft managed keys.

## Response

Resource: azurerm_postgresql_server Arguments: infrastructure_encryption_enabled resource "azurerm_postgresql_server" "example" { ... + infrastructure_encryption_enabled = true }
