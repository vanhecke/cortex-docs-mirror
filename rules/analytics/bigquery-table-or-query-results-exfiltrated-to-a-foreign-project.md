# BigQuery table or query results exfiltrated to a foreign project

ID: analytics/bigquery-table-or-query-results-exfiltrated-to-a-foreign-project
Severity: Informational
Type: analytics_bioc
MITRE: Transfer Data to Cloud Account (T1537)
Tactics: Exfiltration (TA0010)
Data sources: Gcp Audit Log
Modules: Cloud
Tags: Data Detection & Response

A cloud identity exfiltrated BigQuery table data to a foreign storage service.

## Goal

Exfiltrate sensitive data that resides inside BigQuery table.

## Response

Check if {cloud_best_identity_match} intended to transfer data from BigQuery table. Verify if the affected table did not contain any sensitive information.

## Variation 1: BigQuery table or query results exfiltrated to a foreign project by cloud admin identity

Name: BigQuery table or query results exfiltrated to a foreign project by cloud admin identity

## Variation 2: BigQuery table or query results exfiltrated to a foreign project by an unknown identity

Name: BigQuery table or query results exfiltrated to a foreign project by an unknown identity
Severity: Low
