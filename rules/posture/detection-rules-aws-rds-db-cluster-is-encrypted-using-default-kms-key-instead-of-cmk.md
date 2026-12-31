# AWS RDS DB cluster is encrypted using default KMS key instead of CMK
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: RDS_DATABASE_CLUSTER
Clouds: AWS
FID: 60000384
FType: AWS RDS DB cluster is encrypted using default KMS key instead of CMK
GenFinding: yes
Tactic: TA0040 (TA0040)
Tech: T1486 (T1486)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-rds-db-cluster-is-encrypted-using-default-kms-key-instead-of-cmk

## Description

AWS RDS DB clusters encrypted with the default KMS key instead of a customer-managed key (CMK) represent a significant security misconfiguration. Using the default KMS key limits control over encryption key management. AWS RDS utilizes KMS for encryption at rest. Relying on the default KMS key prevents granular control over key rotation, deletion, and access management. Attackers gaining access to the default key could decrypt sensitive data within the RDS cluster. This misconfiguration exposes sensitive data stored in the RDS DB cluster to unauthorized access and compromise. Using a CMK provides enhanced security by enabling independent key lifecycle management, minimizing the blast radius of a potential compromise, and adhering to security best practices. To mitigate this risk, explicitly encrypt all new and existing RDS DB clusters with a CMK. Regularly rotate the CMK, enforce strong access controls through IAM policies restricting access to only authorized users and services, and establish a robust key lifecycle management policy.

## Remediation

Manual steps: RDS Database Cluster - Manual remediation steps: RDS DB clusters can be encrypted only while creating the database cluster. You can't convert an unencrypted DB cluster to an encrypted one. However, you can restore an unencrypted Aurora DB cluster snapshot to an encrypted Aurora DB cluster. For this, specify a KMS encryption key when you restore from the unencrypted DB cluster snapshot. Step 1: To create a 'Snapshot' of the unencrypted DB cluster, https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_CreateSnapshotCluster.html NOTE: As you can't restore from a DB cluster snapshot to an existing DB cluster; a new DB cluster is created when you restore. Once the Snapshot status is 'Available'. Step 2: Follow the below link to restoring the Cluster from a DB Cluster Snapshot, https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_RestoreFromSnapshot.html Once the DB cluster is restored and verified, follow below steps to delete the reported DB cluster, Log in to the AWS Management Console In the console, select the specific region from region drop down on the top right corner, for which the alert is generated. Navigate to 'RDS' dashboard from 'Services' dropdown In the navigation pane, choose 'Databases' In the list of DB instances, choose a writer instance for the DB cluster Choose 'Actions', and then choose 'Delete' FMI: While deleting a RDS DB cluster, customer has to disable 'Enable deletion protection' otherwise instance cannot be deleted While deleting RDS DB instance , AWS application will ask the end user to take Final snapshot If a RDS DB cluster has a writer role instance, then User has to delete the write instance to delete the main cluster (Delete option won't be enabled for main RDS DB cluster)
