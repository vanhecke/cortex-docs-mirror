# An AWS RDS instance was created from a snapshot

ID: analytics/an-aws-rds-instance-was-created-from-a-snapshot
Severity: Informational
Type: analytics_bioc
MITRE: Transfer Data to Cloud Account (T1537)
Tactics: Exfiltration (TA0010)
Data sources: AWS Audit Log
Modules: Cloud
Tags: Cloud Data Asset Stealth Tactics, Cloud Data Asset Configuration, Data Detection & Response

A new AWS RDS instance was created from a publicly available RDS snapshot.

## Goal

Gain access to the RDS instance.* Access confidential data stored in the RDS instance.

## Response

Check the RDS instance status in the AWS console. Verify if the instance is publicly accessible.
