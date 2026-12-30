# GCP IAM Role Deletion

ID: analytics/gcp-iam-role-deletion
Severity: Informational
Type: analytics_bioc
MITRE: Account Access Removal (T1531)
Tactics: Impact (TA0040)
Data sources: Gcp Audit Log
Modules: Cloud

A GCP IAM role was created. An attacker might use this technique to interrupt users' actions.

## Goal

Inhibit users from accessing resources.

## Response

Check which users were affected by the role deletion. Check what other actions were taken by the identity that deleted the role.
