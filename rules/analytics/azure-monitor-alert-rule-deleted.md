# Azure Monitor alert rule deleted
Sev: Informational
Tactic: Execution (TA0002); Defense Impairment (TA0112)
Tech: Disable or Modify Tools (T1685); Command and Scripting Interpreter: Cloud API (T1059.009)
ReqData: Azure Audit Log
DetMods: Cloud
Tags: Cloud Log Tampering Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/azure-monitor-alert-rule-deleted

## Description

An Azure Monitor alert rule was deleted. Azure Monitor alert rules watch telemetry from cloud resources and fire when suspicious or anomalous activity occurs. Adversaries may delete these rules to blind defenders and avoid detection of follow-on malicious activity.

## Attacker's goals

Blind defenders by removing alerts that watch for suspicious cloud activity. Avoid detection of subsequent operations such as data exfiltration, lateral movement, or persistence.

## Investigative actions

Identify which alert rule was deleted (metric, scheduled query, or activity-log alert) and what it was watching. Verify whether the identity that performed the deletion is authorized to manage Azure Monitor alert rules. Check the Azure Activity Log for the caller's other recent operations in the subscription / resource group. Look for correlated suspicious activity such as resource modifications, role assignments, or diagnostic-settings changes that would normally have been alerted on. Re-create the alert rule (or restore from infrastructure-as-code) to re-establish monitoring coverage.

## Variations (fields that differ from the rule above)

### Unusual Azure Monitor alert rule deletion
Sev: Low

### Azure Monitor alert rule deleted by compute workload
Sev: Low
