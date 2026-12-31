# BigQuery table or query results exfiltrated to a foreign project
Sev: Informational
Tactic: Exfiltration (TA0010)
Tech: Transfer Data to Cloud Account (T1537)
ReqData: Gcp Audit Log
DetMods: Cloud
Tags: Data Detection & Response
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/bigquery-table-or-query-results-exfiltrated-to-a-foreign-project

## Description

A cloud identity exfiltrated BigQuery table data to a foreign storage service.

## Attacker's goals

Exfiltrate sensitive data that resides inside BigQuery table.

## Investigative actions

Check if {cloud_best_identity_match} intended to transfer data from BigQuery table. Verify if the affected table did not contain any sensitive information.

## Variations (fields that differ from the rule above)

### BigQuery table or query results exfiltrated to a foreign project by cloud admin identity

### BigQuery table or query results exfiltrated to a foreign project by an unknown identity
Sev: Low
