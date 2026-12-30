# GCP IAM Service Account Key Deletion

ID: analytics/gcp-iam-service-account-key-deletion
Severity: Informational
Type: analytics_bioc
MITRE: Account Access Removal (T1531)
Tactics: Impact (TA0040)
Data sources: Gcp Audit Log
Modules: Cloud
Tags: Non-Human Identity Analytics

A GCP IAM service account key was deleted. An attacker might use this technique to interrupt business operations.

## Goal

Account access removal.

## Response

Check which operations were corrupted after the deletion.
