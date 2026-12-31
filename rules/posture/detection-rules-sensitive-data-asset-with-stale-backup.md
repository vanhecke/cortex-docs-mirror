# Sensitive Data Asset with Stale Backup
Sev: High
Type: Detection
Cat: DATA
Module: DSPM
Assets: AWS_REDSHIFT_CLUSTER_SNAPSHOTS; EBS_VOLUME; RDS_DATABASE_CLUSTER; RDS_DATABASE_INSTANCE
Clouds: AWS
GenFinding: no
Tactic: TA0040 (TA0040)
Tech: T1490 (T1490)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/sensitive-data-asset-with-stale-backup

## Description

This rule detects sensitive data assets whose most recent backup is older than 90 days. Stale backups represent a critical gap in an organization's disaster recovery and business continuity plan. Ensuring that sensitive data is backed up regularly is essential for mitigating the impact of data loss incidents and maintaining operational resilience.

## Remediation

Manual steps: EBS Volume - Create New Snapshot for EBS Volume: Navigate to the Amazon EC2 console. In the left-hand menu, under Elastic Block Store, choose Volumes. Select the EBS volume {entity} that contains sensitive data. Choose the Actions menu, then select Create snapshot. Enter a descriptive name such as {entity}-fresh-backup and optionally add tags like sensitivity=high. Click Create snapshot to start the backup process. Verify snapshot creation under Snapshots and ensure encryption with the correct KMS key. RDS Database Instance - Create New Backup for RDS Database Instance: Navigate to the Amazon RDS console. In the left-hand menu, choose Databases. Select the database instance {entity}. From the Actions dropdown, choose Take snapshot. Enter a unique name such as {entity}-fresh-backup. Confirm the correct encryption key is selected and click Take snapshot. Monitor the snapshot creation progress under the Snapshots section and verify status is Available. RDS Database Cluster - Create New Backup for RDS Database Cluster: Navigate to the Amazon RDS console. In the left-hand menu, select Databases. Choose the database cluster {entity} that contains sensitive data. Click the Actions button and select Take snapshot. Provide a snapshot name such as {entity}-fresh-cluster-backup. Confirm that the correct encryption key (KMS CMK) is being used to protect sensitive data. Click Take snapshot and wait for the snapshot status to become Available under the Snapshots section. AWS Redshift Cluster Snapshots - Create New Snapshot for Redshift Cluster: Navigate to the Amazon Redshift console. In the left-hand menu, choose Clusters. Select the Redshift cluster {entity} that contains sensitive data. Choose the Actions menu, then select Create snapshot. Enter a snapshot identifier such as {entity}-fresh-backup. Click Create snapshot to start the backup process. Verify the snapshot status is Available under the Snapshots section in the left-hand menu.
