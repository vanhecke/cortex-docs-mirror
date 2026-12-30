# GCP logging sink modification

ID: analytics/gcp-logging-sink-modification
Severity: Informational
Type: analytics_bioc
MITRE: Disable or Modify Tools (T1685), Disable or Modify Tools: Disable or Modify Cloud Log (T1685.002)
Tactics: Defense Impairment (TA0112)
Data sources: Gcp Audit Log
Modules: Cloud
Tags: Cloud Log Tampering Analytics

A GCP logging sink entity was modified. Logs that match the logging sink rule will not arrive at their destination. An attacker might use this technique to evade detection.

## Goal

Evade detection by limiting collected data.

## Response

Identify the relevant logs impacted by the modification. Review The cloud identity activity before and after the logging sink modification.

## Variation 1: GCP logging sink modification

Severity: Medium
MITRE: Disable or Modify Tools (T1685), Disable or Modify Tools: Disable or Modify Cloud Log (T1685.002), Cloud Service Discovery (T1526)
Tactics: Defense Impairment (TA0112), Discovery (TA0007)

## Variation 2: GCP logging sink modification

Severity: Low
