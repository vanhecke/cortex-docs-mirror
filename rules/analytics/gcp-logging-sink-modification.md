# GCP logging sink modification
Sev: Informational
Tactic: Defense Impairment (TA0112)
Tech: Disable or Modify Tools (T1685); Disable or Modify Tools: Disable or Modify Cloud Log (T1685.002)
ReqData: Gcp Audit Log
DetMods: Cloud
Tags: Cloud Log Tampering Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/gcp-logging-sink-modification

## Description

A GCP logging sink entity was modified. Logs that match the logging sink rule will not arrive at their destination. An attacker might use this technique to evade detection.

## Attacker's goals

Evade detection by limiting collected data.

## Investigative actions

Identify the relevant logs impacted by the modification. Review The cloud identity activity before and after the logging sink modification.

## Variations (fields that differ from the rule above)

### GCP logging sink modification
Sev: Medium
Tactic: Defense Impairment (TA0112); Discovery (TA0007)
Tech: Disable or Modify Tools (T1685); Disable or Modify Tools: Disable or Modify Cloud Log (T1685.002); Cloud Service Discovery (T1526)

### GCP logging sink modification
Sev: Low
