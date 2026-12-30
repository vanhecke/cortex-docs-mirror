# Azure Monitor log profile does not capture all activities misconfiguration detected in code

ID: appsec/appsec_azure_38
Severity: Low
Tags: cortex-cloud, appsec

A log profile controls how the activity log is exported. Configuring the log profile to collect logs for the categories Write, Delete and Action ensures that all control/management plane activities performed on the subscription are exported. We recommend you configure the log profile to export all activities from the control/management plane.

## Response

Resource: azurerm_monitor_log_profile Arguments: categories resource "azurerm_monitor_log_profile" "example" { ... categories = [ + "Action", + "Delete", + "Write", ] }
