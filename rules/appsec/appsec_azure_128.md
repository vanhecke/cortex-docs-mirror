# PostgreSQL server does not enable Threat Detection policy misconfiguration detected in code

ID: appsec/appsec_azure_128
Severity: Low
Tags: cortex-cloud, appsec

Enable Advanced Threat Detection on your non-Basic tier Azure database for PostgreSQL servers to detect anomalous activities indicating unusual and potentially harmful attempts to access or exploit databases.

## Response

Resource: azurerm_postgresql_server Arguments: threat_detection_policy.enabled resource "azurerm_postgresql_server" "example" { ... + threat_detection_policy { + enabled = true } }
