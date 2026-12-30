# Azure Resource Group Deletion

ID: analytics/azure-resource-group-deletion
Severity: Informational
Type: analytics_bioc
MITRE: Data Destruction (T1485), Disable or Modify Tools (T1685), Disable or Modify Tools: Disable or Modify Cloud Log (T1685.002)
Tactics: Impact (TA0040), Defense Impairment (TA0112)
Data sources: Azure Audit Log
Modules: Cloud

Resource group deletion permanently deletes all resources within the group, An attacker might use this technique to avoid detection or destroy procedures/data.

## Goal

Evade detection.

## Response

Check which resource group was deleted.
