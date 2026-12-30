# AWS Backup vault was deleted

ID: analytics/aws-backup-vault-was-deleted
Severity: Informational
Type: analytics_bioc
MITRE: Inhibit System Recovery (T1490)
Tactics: Impact (TA0040)
Data sources: AWS Audit Log
Modules: Cloud
Tags: Cloud Data Asset Disaster Recovery Risks, Cloud Data Asset Protection Tampering, Data Detection & Response

An AWS Backup vault was deleted by a cloud identity.

## Goal

Destroy all backup data stored in the vault to prevent recovery after a ransomware or destructive attack. Deleting a vault is more impactful than deleting individual recovery points as it wipes all backups at once.

## Response

Confirm that the identity intended to delete this backup vault. Determine whether the vault contained recovery points for critical resources. Review further actions performed by the identity. Check whether other backup vaults or recovery points remain for the affected resources.

## Variation 1: AWS Backup vault was deleted from a production account

Name: AWS Backup vault was deleted from a production account
Severity: Low
Description: An AWS Backup vault was deleted by a cloud identity. The backup vault was deleted from a production account.

## Variation 2: AWS Backup vault was deleted for the first time by this identity

Name: AWS Backup vault was deleted for the first time by this identity
Severity: Low
Description: An AWS Backup vault was deleted by a cloud identity. This is the first time this identity has deleted an AWS Backup vault.
