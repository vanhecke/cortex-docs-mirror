# GCP SQL MySQL DB instance point-in-time recovery backup (Binary logs) is not enabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_SQL_DB_INSTANCE
Clouds: GCP
FID: 60000071
FType: GCP SQL MySQL DB instance point-in-time recovery backup (Binary logs) is not enabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-sql-mysql-db-instance-point-in-time-recovery-backup-binary-logs-is-not-enabled

## Description

Cloud SQL MySQL DB instances lacking point-in-time recovery (PITR) are vulnerable to data loss. Enabling PITR ensures data recoverability to a specific point in time. The Cloud SQL MySQL service allows for configuring automated backups, including PITR. Disabling this setting eliminates the ability to restore a database to a previous state. An attacker could potentially exploit a system compromise to corrupt or delete data, resulting in unrecoverable data loss without PITR. Without PITR, data loss due to accidental deletion, malicious activity, or infrastructure failures cannot be easily reversed. The inability to restore to a previous point in time significantly impacts business continuity and data integrity, potentially leading to financial losses and reputational damage. PITR provides a critical safeguard against these risks. Enable automated backups with PITR for all Cloud SQL MySQL DB instances. Regularly verify backup functionality through test restorations. Establish a robust backup and recovery plan that includes retention policies and procedures to ensure business continuity.

## Remediation

Follow the below mentioned URL to enable point-in-time recovery backup (Binary logs) for the reported MySQL instance: https://cloud.google.com/sql/docs/mysql/backup-recovery/pitr
