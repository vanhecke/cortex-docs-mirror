# Azure Network Watcher Deletion

ID: analytics/azure-network-watcher-deletion
Severity: Low
Type: analytics_bioc
MITRE: Disable or Modify Tools (T1685), Disable or Modify Tools: Disable or Modify Cloud Log (T1685.002)
Tactics: Defense Impairment (TA0112)
Data sources: Azure Audit Log
Modules: Cloud
Tags: Cloud Log Tampering Analytics

Azure Network Watchers are used for monitoring and diagnosing Azure resources. An attacker might use this technique to avoid security mitigations.

## Goal

Avoid security mitigations and detections.

## Response

Check which devices are monitored by the deleted Network Watcher.
