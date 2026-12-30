# Azure Activity Log retention should not be set to less than 365 days misconfiguration detected in co

ID: appsec/appsec_azure_37
Severity: Low
Tags: cortex-cloud, appsec

A log profile controls how the activity log is exported and retained. Since the average time to detect a breach is 210 days, the activity log should be retained for 365 days or more, providing time to respond to any incidents. We recommend you set activity log retention for 365 days or greater.

## Response

Resource: azurerm_monitor_log_profile Arguments: retention policy Option 1 Option 2 resource "azurerm_monitor_log_profile" "example" { name = "default" categories = [ "Action", "Delete", "Write", ] locations = [ "westus", "global", ] + retention_policy { + enabled = true + days = 365 } } --- resource "azurerm_monitor_log_profile" "example" { name = "default" categories = [ "Action", "Delete", "Write", ] locations = [ "westus", "global", ] + retention_policy { + enabled = false + days = 0 } }
