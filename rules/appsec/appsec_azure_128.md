# PostgreSQL server does not enable Threat Detection policy misconfiguration detected in code
RuleID: APPSEC_AZURE_128
Sev: LOW
Cat: Monitoring
Subcat: Alerting And Notifications
FW: Terraform, Terraform Plan
Prov: AZURE
Tags: cortex-cloud; appsec
src: iac-security/monitoring/appsec-azure-128

## Impact

Enable Advanced Threat Detection on your non-Basic tier Azure database for PostgreSQL servers to detect anomalous activities indicating unusual and potentially harmful attempts to access or exploit databases.

## How to Fix

Resource: azurerm_postgresql_server Arguments: threat_detection_policy.enabled resource "azurerm_postgresql_server" "example" { ... + threat_detection_policy { + enabled = true } }
