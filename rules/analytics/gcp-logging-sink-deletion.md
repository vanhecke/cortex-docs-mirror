# GCP logging sink deletion
Sev: Informational
Tactic: Defense Impairment (TA0112)
Tech: Disable or Modify Tools (T1685); Disable or Modify Tools: Disable or Modify Cloud Log (T1685.002)
ReqData: Gcp Audit Log
DetMods: Cloud
Tags: Cloud Log Tampering Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/gcp-logging-sink-deletion

## Description

A GCP logging sink entity was deleted. Logs that match the logging sink rule will not arrive at their destination. An attacker might use this technique to evade detection.

## Attacker's goals

Evade detection by limiting collected data.

## Investigative actions

Identify the logs impacted by the deletion. Review cloud identity activity before and after the deletion.

## Variations (fields that differ from the rule above)

### GCP logging sink deletion
Sev: Low
