# GCP logging sink deletion

ID: analytics/gcp-logging-sink-deletion
Severity: Informational
Type: analytics_bioc
MITRE: Disable or Modify Tools (T1685), Disable or Modify Tools: Disable or Modify Cloud Log (T1685.002)
Tactics: Defense Impairment (TA0112)
Data sources: Gcp Audit Log
Modules: Cloud
Tags: Cloud Log Tampering Analytics

A GCP logging sink entity was deleted. Logs that match the logging sink rule will not arrive at their destination. An attacker might use this technique to evade detection.

## Goal

Evade detection by limiting collected data.

## Response

Identify the logs impacted by the deletion. Review cloud identity activity before and after the deletion.

## Variation 1: GCP logging sink deletion

Severity: Low
