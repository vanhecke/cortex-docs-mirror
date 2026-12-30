# GCP Storage Bucket Permissions Modification

ID: analytics/gcp-storage-bucket-permissions-modification
Severity: Informational
Type: analytics_bioc
MITRE: File and Directory Permissions Modification (T1222)
Tactics: Defense Impairment (TA0112)
Data sources: Gcp Audit Log
Modules: Cloud
Tags: Cloud Data Asset Disaster Recovery Risks, Cloud Data Asset Configuration, Data Detection & Response

A GCP storage bucket's IAM permissions were modified. An attacker might use this technique to expose sensitive data or cause data loss.

## Goal

Exfiltrate information.

## Response

Check which data exists in the modified bucket and its classification. Look for events that involve actions for the bucket data.
