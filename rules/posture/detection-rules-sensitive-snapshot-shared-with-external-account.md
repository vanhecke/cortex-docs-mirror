# Sensitive Snapshot Shared with External Account
Sev: High
Type: Detection
Cat: DATA
Module: DSPM
Assets: AWS_REDSHIFT_CLUSTER_SNAPSHOTS; EBS_SNAPSHOT; RDS_DATABASE_CLUSTER_SNAPSHOT; RDS_DATABASE_SNAPSHOT
Clouds: AWS
GenFinding: no
Tactic: TA0010 (TA0010)
Tech: T1078 (T1078)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/sensitive-snapshot-shared-with-external-account

## Description

This rule detects sensitive snapshots that have been shared with external accounts. Since snapshots contain full copies of critical resources, sharing them outside the organization exposes sensitive information to potential misuse or compromise. Attackers or untrusted third parties with access to these snapshots can exfiltrate data, replicate systems, or leverage the information in further attacks. Access to sensitive snapshots should be limited strictly to internal organizational accounts, with external sharing disabled unless explicitly required and tightly controlled.

## Remediation

Manual steps: RDS Database Snapshot - Remove External Sharing for RDS Database Snapshot: Navigate to the Amazon RDS console. In the left-hand menu, choose Snapshots and select the database snapshot {entity}. Click on Actions button on top right. Click on Share snapshot. Identify external AWS accounts that the snapshot is shared with and select Delete for those accounts. Click Save or confirm to update the permissions. RDS Database Cluster Snapshot - Remove External Sharing for RDS Database Cluster Snapshot: Navigate to the Amazon RDS console. In the left-hand menu, choose Snapshots and select the database snapshot {entity}. Click on Actions button on top right. Click on Share snapshot. Identify external AWS accounts that the snapshot is shared with and select Delete for those accounts. Click Save or confirm to update the permissions. EBS Snapshot - Remove External Sharing for EBS Snapshot: Navigate to the Amazon EC2 console. In the left-hand menu, under Elastic Block Store, choose Snapshots. Select the snapshot {entity}. Choose the Snapshot settings tab to review sharing settings. Choose on Modify permissions. Select any external AWS accounts listed under Shared accounts. Click on Remove selected. Click on Modify permissions. AWS Redshift Cluster Snapshots - Remove External Sharing for Redshift Cluster Snapshot: Navigate to the Amazon Redshift console. In the left navigation pane, select Snapshots. Choose the cluster snapshot {entity}. Go to the Snapshot access section. Click on Remove account for evry external AWS account IDs listed under shared accounts. Click on Save.
