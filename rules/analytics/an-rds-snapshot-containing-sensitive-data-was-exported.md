# An RDS snapshot containing sensitive data was exported

ID: analytics/an-rds-snapshot-containing-sensitive-data-was-exported
Severity: Informational
Type: analytics_bioc
MITRE: Transfer Data to Cloud Account (T1537)
Tactics: Exfiltration (TA0010)
Data sources: AWS Audit Log
Modules: Cloud
Tags: Data Detection & Response, Cloud Data Asset Exfiltration

An RDS snapshot containing sensitive data was exported to an S3 bucket.

## Goal

Exfiltrate data to an unknown bucket.

## Response

Check the legitimacy of the destination bucket. Review further logs for the source RDS instance. Review further actions performed by the identity.
