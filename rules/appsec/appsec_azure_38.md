# Azure Monitor log profile does not capture all activities misconfiguration detected in code
RuleID: APPSEC_AZURE_38
Sev: LOW
Cat: Logging
Subcat: Disabled or missing
FW: ARM, Bicep, Terraform, Terraform Plan
Prov: AZURE
MappedRule: 03a90ea7-d8f5-4761-beb7-ffcc24237741
Tags: cortex-cloud; appsec
src: iac-security/logging/appsec-azure-38

## Impact

A log profile controls how the activity log is exported. Configuring the log profile to collect logs for the categories Write, Delete and Action ensures that all control/management plane activities performed on the subscription are exported. We recommend you configure the log profile to export all activities from the control/management plane.

## How to Fix

Resource: azurerm_monitor_log_profile Arguments: categories resource "azurerm_monitor_log_profile" "example" { ... categories = [ + "Action", + "Delete", + "Write", ] }
