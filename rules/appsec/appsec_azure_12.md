# Azure Network Watcher Network Security Group (NSG) flow logs retention is less than 90 days misconfi

ID: appsec/appsec_azure_12
Severity: Low
Tags: cortex-cloud, appsec

Flow logs enable capturing information about IP traffic flowing in and out of network security groups. Logs can be used to check for anomalies and give insight into suspected breaches. We recommend your Network Security Group (NSG) Flow Log Retention Period is set to greater than or equal to 90 days.

## Response

Resource: azurerm_network_watcher_flow_log Arguments: days resource "azurerm_network_watcher_flow_log" "test" { ... + retention_policy { + enabled = true + days = <90 or greater> } }
