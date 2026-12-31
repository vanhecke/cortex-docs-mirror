# Azure Network Watcher Network Security Group (NSG) flow logs retention is less than 90 days misconfi
RuleID: APPSEC_AZURE_12
Sev: LOW
Cat: Logging
Subcat: Retention
FW: ARM, Bicep, Terraform, Terraform Plan
Prov: AZURE
MappedRule: 7c0570f7-d467-4652-b699-9189d5fe86a3
Tags: cortex-cloud; appsec
src: iac-security/logging/appsec-azure-12

## Impact

Flow logs enable capturing information about IP traffic flowing in and out of network security groups. Logs can be used to check for anomalies and give insight into suspected breaches. We recommend your Network Security Group (NSG) Flow Log Retention Period is set to greater than or equal to 90 days.

## How to Fix

Resource: azurerm_network_watcher_flow_log Arguments: days resource "azurerm_network_watcher_flow_log" "test" { ... + retention_policy { + enabled = true + days = <90 or greater> } }
