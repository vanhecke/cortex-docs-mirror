# Azure diagnostic configuration deletion

ID: analytics/azure-diagnostic-configuration-deletion
Severity: Informational
Type: analytics_bioc
MITRE: Disable or Modify Tools (T1685), Disable or Modify Tools: Disable or Modify Cloud Log (T1685.002)
Tactics: Defense Impairment (TA0112)
Data sources: Azure Audit Log
Modules: Cloud
Tags: Cloud Log Tampering Analytics

An attacker might delete the Azure diagnostic settings to evade detection.

## Goal

Evade detection.

## Response

Check the identity and its actions after the deletion action.
