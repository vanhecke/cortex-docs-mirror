# GCP Logging Bucket Deletion

ID: analytics/gcp-logging-bucket-deletion
Severity: Informational
Type: analytics_bioc
MITRE: Disable or Modify Tools (T1685), Disable or Modify Tools: Disable or Modify Cloud Log (T1685.002)
Tactics: Defense Impairment (TA0112)
Data sources: Gcp Audit Log
Modules: Cloud
Tags: Cloud Data Asset Disaster Recovery Risks, Data Detection & Response, Cloud Log Tampering Analytics

A GCP logging bucket was deleted. An attacker might delete the bucket to evade detection.

## Goal

Evade detection.

## Response

Check which logs were affected by the bucket deletion. Check The cloud identity activity prior/after to the bucket deletion.
