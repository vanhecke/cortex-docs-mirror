# AWS Backup recovery point deletion

ID: analytics/aws-backup-recovery-point-deletion
Severity: Informational
Type: analytics_bioc
MITRE: Inhibit System Recovery (T1490)
Tactics: Impact (TA0040)
Data sources: AWS Audit Log
Modules: Cloud

An attempt was made to delete an AWS Backup recovery point.

## Goal

Adversaries may delete backup recovery points to prevent system recovery after compromise.

## Response

Identify the deleted recovery point and its associated resource. Investigate the identity that performed the deletion and review recent related activity.
