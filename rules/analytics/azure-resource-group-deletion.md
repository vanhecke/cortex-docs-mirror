# Azure Resource Group Deletion
Sev: Informational
Tactic: Impact (TA0040); Defense Impairment (TA0112)
Tech: Data Destruction (T1485); Disable or Modify Tools (T1685); Disable or Modify Tools: Disable or Modify Cloud Log (T1685.002)
ReqData: Azure Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 3 Hours
src: analytics-alerts/alerts-by-name/azure-resource-group-deletion

## Description

Resource group deletion permanently deletes all resources within the group, An attacker might use this technique to avoid detection or destroy procedures/data.

## Attacker's goals

Evade detection.

## Investigative actions

Check which resource group was deleted.
