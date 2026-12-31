# Log monitoring disabled for Azure Synapse SQL Pool misconfiguration detected in code
RuleID: APPSEC2_AZURE_54
Sev: LOW
Cat: Logging
Subcat: Disabled or missing
FW: ARM, Bicep, Terraform, Terraform Plan
Prov: AZURE
Tags: cortex-cloud; appsec
src: iac-security/ai-and-machine-learning/appsec2-azure-54

## Impact

This rule detects whether log monitoring is enabled for Synapse SQL Pools in Microsoft Azure. Log monitoring is an important security measure as it helps in tracking database activities, detecting suspicious behavior, and responding to potential security incidents. Without log monitoring, organizations may be unable to detect unauthorized access or misuse of data, making it harder to protect sensitive information and meet compliance requirements.

## How to Fix

Terraform Resource: azurerm_synapse_sql_pool, azurerm_synapse_sql_pool_extended_auditing_policy Arguments: log_monitoring_enabled Ensure all azurerm_synapse_sql_pool resources are associated with an azurerm_synapse_sql_pool_extended_auditing_policy resource. In this example, log monitoring for Azure Synapse SQL Pools is enforced using Terraform templates. resource "azurerm_synapse_sql_pool" "example" { ... } resource "azurerm_synapse_sql_pool_extended_auditing_policy" "example" { sql_pool_id = azurerm_synapse_sql_pool.example.id - log_monitoring_enabled = false + log_monitoring_enabled = true }
