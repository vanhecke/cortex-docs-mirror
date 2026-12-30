# A GCP Cloud SQL DB instance was exported from a production account

ID: analytics/a-gcp-cloud-sql-db-instance-was-exported-from-a-production-account
Severity: Informational
Type: analytics_bioc
MITRE: Transfer Data to Cloud Account (T1537)
Tactics: Exfiltration (TA0010)
Data sources: Gcp Audit Log
Modules: Cloud
Tags: Data Detection & Response, Cloud Data Asset Exfiltration

A GCP Cloud SQL DB instance was exported to a storage bucket. The DB instance was exported from a production account.

## Goal

Exfiltrate data to an unknown bucket.

## Response

Check the legitimacy of the referenced destination bucket. Review further logs for the source Cloud DB instance. Review further actions performed by the identity.
