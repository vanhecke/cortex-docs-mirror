# A Cloud DB instance was exported to an unknown destination

ID: analytics/a-cloud-db-instance-was-exported-to-an-unknown-destination
Severity: Informational
Type: analytics_bioc
MITRE: Transfer Data to Cloud Account (T1537)
Tactics: Exfiltration (TA0010)
Data sources: Gcp Audit Log
Modules: Cloud
Tags: Data Detection & Response, Cloud Data Asset Exfiltration

A Cloud DB instance was exported to a foreign storage destination. The destination storage has not been seen in the organization in the last 30 days.

## Goal

Exfiltrate sensitive database content to an external or attacker-controlled bucket.

## Response

Verify if the destination bucket is authorized for data export. Investigate the identity performing the action for unusual behavior or lack of authorization. Assess the sensitivity of the data within the source Cloud DB instance to determine impact.
