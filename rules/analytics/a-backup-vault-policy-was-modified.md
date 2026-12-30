# A Backup vault policy was modified

ID: analytics/a-backup-vault-policy-was-modified
Severity: Low
Type: analytics_bioc
MITRE: Transfer Data to Cloud Account (T1537)
Tactics: Exfiltration (TA0010)
Data sources: AWS Audit Log
Modules: Cloud
Tags: Cloud Data Asset Configuration, Data Detection & Response

A cloud identity has modified backup vault access policy.

## Goal

Manipulate access to a backup vault.

## Response

Check if the {identity_name} intended to modify the backup vault policy. Check additional activity by {identity_name}.
