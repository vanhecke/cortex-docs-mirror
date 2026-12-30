# Azure Monitor alert rule deleted

ID: analytics/azure-monitor-alert-rule-deleted
Severity: Informational
Type: analytics_bioc
MITRE: Disable or Modify Tools (T1685), Command and Scripting Interpreter: Cloud API (T1059.009)
Tactics: Execution (TA0002), Defense Impairment (TA0112)
Data sources: Azure Audit Log
Modules: Cloud
Tags: Cloud Log Tampering Analytics

An Azure Monitor alert rule was deleted. Azure Monitor alert rules watch telemetry from cloud resources and fire when suspicious or anomalous activity occurs. Adversaries may delete these rules to blind defenders and avoid detection of follow-on malicious activity.

## Goal

Blind defenders by removing alerts that watch for suspicious cloud activity. Avoid detection of subsequent operations such as data exfiltration, lateral movement, or persistence.

## Response

Identify which alert rule was deleted (metric, scheduled query, or activity-log alert) and what it was watching. Verify whether the identity that performed the deletion is authorized to manage Azure Monitor alert rules. Check the Azure Activity Log for the caller's other recent operations in the subscription / resource group. Look for correlated suspicious activity such as resource modifications, role assignments, or diagnostic-settings changes that would normally have been alerted on. Re-create the alert rule (or restore from infrastructure-as-code) to re-establish monitoring coverage.

## Variation 1: Unusual Azure Monitor alert rule deletion

Name: Unusual Azure Monitor alert rule deletion
Severity: Low

## Variation 2: Azure Monitor alert rule deleted by compute workload

Name: Azure Monitor alert rule deleted by compute workload
Severity: Low
