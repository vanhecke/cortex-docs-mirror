# An unusual cloud identity was granted permissions to a BigQuery resource

ID: analytics/an-unusual-cloud-identity-was-granted-permissions-to-a-bigquery-resource
Severity: Informational
Type: analytics_bioc
MITRE: Transfer Data to Cloud Account (T1537), Modify Cloud Compute Infrastructure (T1578)
Tactics: Exfiltration (TA0010), Defense Impairment (TA0112)
Data sources: Gcp Audit Log
Modules: Cloud
Tags: Data Detection & Response

An unusual cloud identity was granted permissions to a BigQuery table or dataset.

## Goal

Exfiltrate sensitive data that resides inside BigQuery tables or datasets.

## Response

Check if {cloud_best_identity_match} intended to change BigQuery resource policy. Verify if the affected tables or datasets did not contain any sensitive information.

## Variation 1: Cloud admin granted an unknown identity permissions to a BigQuery resource

Name: Cloud admin granted an unknown identity permissions to a BigQuery resource
