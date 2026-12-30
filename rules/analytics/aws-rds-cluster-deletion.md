# AWS RDS cluster deletion

ID: analytics/aws-rds-cluster-deletion
Severity: Informational
Type: analytics_bioc
MITRE: Data Destruction (T1485)
Tactics: Impact (TA0040)
Data sources: AWS Audit Log
Modules: Cloud
Tags: Cloud Data Asset Disaster Recovery Risks, Data Detection & Response

A previously provisioned DB cluster (RDS) was deleted. When a DB cluster is being deleted, all automated backups for that DB cluster are deleted and can't be recovered.

## Goal

Destruction of data.

## Response

Check which cluster was deleted. Check if there are any manual backups for that cluster (as they are not affected by this action).
