# An unusual cloud identity was granted permissions to a BigQuery resource
Sev: Informational
Tactic: Exfiltration (TA0010); Defense Impairment (TA0112)
Tech: Transfer Data to Cloud Account (T1537); Modify Cloud Compute Infrastructure (T1578)
ReqData: Gcp Audit Log
DetMods: Cloud
Tags: Data Detection & Response
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/an-unusual-cloud-identity-was-granted-permissions-to-a-bigquery-resource

## Description

An unusual cloud identity was granted permissions to a BigQuery table or dataset.

## Attacker's goals

Exfiltrate sensitive data that resides inside BigQuery tables or datasets.

## Investigative actions

Check if {cloud_best_identity_match} intended to change BigQuery resource policy. Verify if the affected tables or datasets did not contain any sensitive information.

## Variations (fields that differ from the rule above)

### Cloud admin granted an unknown identity permissions to a BigQuery resource
