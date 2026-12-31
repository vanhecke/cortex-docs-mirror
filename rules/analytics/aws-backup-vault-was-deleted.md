# AWS Backup vault was deleted
Sev: Informational
Tactic: Impact (TA0040)
Tech: Inhibit System Recovery (T1490)
ReqData: AWS Audit Log
DetMods: Cloud
Tags: Cloud Data Asset Disaster Recovery Risks, Cloud Data Asset Protection Tampering, Data Detection & Response
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/aws-backup-vault-was-deleted

## Description

An AWS Backup vault was deleted by a cloud identity.

## Attacker's goals

Destroy all backup data stored in the vault to prevent recovery after a ransomware or destructive attack. Deleting a vault is more impactful than deleting individual recovery points as it wipes all backups at once.

## Investigative actions

Confirm that the identity intended to delete this backup vault. Determine whether the vault contained recovery points for critical resources. Review further actions performed by the identity. Check whether other backup vaults or recovery points remain for the affected resources.

## Variations (fields that differ from the rule above)

### AWS Backup vault was deleted from a production account
Sev: Low

**Description:**
An AWS Backup vault was deleted by a cloud identity. The backup vault was deleted from a production account.

### AWS Backup vault was deleted for the first time by this identity
Sev: Low

**Description:**
An AWS Backup vault was deleted by a cloud identity. This is the first time this identity has deleted an AWS Backup vault.
