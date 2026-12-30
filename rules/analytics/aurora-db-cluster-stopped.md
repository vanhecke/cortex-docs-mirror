# Aurora DB cluster stopped

ID: analytics/aurora-db-cluster-stopped
Severity: Informational
Type: analytics_bioc
MITRE: Service Stop (T1489)
Tactics: Impact (TA0040)
Data sources: AWS Audit Log
Modules: Cloud
Tags: Cloud Data Asset Disaster Recovery Risks, Data Detection & Response

An Aurora DB cluster (RDS) was stopped.

## Goal

This may assist an attacker to exfiltrate sensitive information.

## Response

Check if the identity intended to stop the cluster. Check if this DB contains sensitive information. Check encryption for the DB cluster (at rest).
