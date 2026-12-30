# GCP Service Account Deletion

ID: analytics/gcp-service-account-deletion
Severity: Informational
Type: analytics_bioc
MITRE: Account Access Removal (T1531)
Tactics: Impact (TA0040)
Data sources: Gcp Audit Log
Modules: Cloud
Tags: Non-Human Identity Analytics

A GCP service account was deleted. An attacker might use this technique to remove access to valid accounts.

## Goal

Account access removal.

## Response

Check which operations were corrupted after the deletion.
