# Suspicious EBS snapshots deletion

ID: analytics/suspicious-ebs-snapshots-deletion
Severity: Low
Type: analytics
MITRE: Inhibit System Recovery (T1490)
Tactics: Impact (TA0040)
Data sources: AWS Audit Log
Modules: Cloud

An identity deleted multiple EBS snapshots from the project, considerably more than usual.

## Goal

Adversaries may delete data to prevent the recovery of a corrupted system.

## Response

Identify the deleted snapshots and their associated resources. Investigate the identity that performed the deletion and review recent related activity.

## Variation 1: A non administrative identity successfully deleted multiple snapshots from a project

Name: A non administrative identity successfully deleted multiple snapshots from a project
Severity: Medium
