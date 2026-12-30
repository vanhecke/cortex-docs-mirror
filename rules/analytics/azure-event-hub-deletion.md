# Azure Event Hub Deletion

ID: analytics/azure-event-hub-deletion
Severity: Low
Type: analytics_bioc
MITRE: Disable or Modify Tools (T1685), Disable or Modify Tools: Disable or Modify Cloud Log (T1685.002)
Tactics: Defense Impairment (TA0112)
Data sources: Azure Audit Log
Modules: Cloud
Tags: Cloud Log Tampering Analytics

An Azure event hub was deleted. An attacker might use this technique to evade detection.

## Goal

Evade detection.

## Response

Check what actions were taken by the identity that deleted the event hub.
