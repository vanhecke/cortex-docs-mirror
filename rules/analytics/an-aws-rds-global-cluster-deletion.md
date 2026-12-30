# An AWS RDS Global Cluster Deletion

ID: analytics/an-aws-rds-global-cluster-deletion
Severity: Informational
Type: analytics_bioc
MITRE: Data Destruction (T1485)
Tactics: Impact (TA0040)
Data sources: AWS Audit Log
Modules: Cloud
Tags: Cloud Data Asset Disaster Recovery Risks, Data Detection & Response

An AWS RDS global cluster was deleted.

## Goal

Destruction of data.

## Response

Check for existing backups for the deleted cluster. Check if a secondary cluster exists, which was detached before the global deletion.
