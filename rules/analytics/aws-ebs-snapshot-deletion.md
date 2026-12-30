# AWS EBS snapshot deletion

ID: analytics/aws-ebs-snapshot-deletion
Severity: Informational
Type: analytics_bioc
MITRE: Inhibit System Recovery (T1490)
Tactics: Impact (TA0040)
Data sources: AWS Audit Log
Modules: Cloud

An attempt was made to delete an EBS snapshot.

## Goal

Adversaries may delete data to prevent the recovery of a corrupted system.

## Response

Identify the deleted snapshot and its associated resource. Investigate the identity that performed the deletion and review recent related activity.
