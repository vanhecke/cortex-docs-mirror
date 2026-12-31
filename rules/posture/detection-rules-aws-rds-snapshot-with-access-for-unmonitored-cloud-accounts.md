# AWS RDS Snapshot with access for unmonitored cloud accounts
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: RDS_DATABASE_SNAPSHOT
Clouds: AWS
FID: 60000052
FType: AWS RDS Snapshot with access for unmonitored cloud accounts
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-rds-snapshot-with-access-for-unmonitored-cloud-accounts

## Description

Unmonitored cloud accounts possessing access to AWS RDS snapshots pose a significant security risk. RDS snapshots containing sensitive data could be accessed and potentially exfiltrated by unauthorized entities. AWS Relational Database Service (RDS) snapshots store backups of database instances. Granting 'read' or 'write' access to unmonitored cloud accounts allows these accounts to potentially download or modify the snapshot data. This misconfiguration exposes sensitive data to unauthorized access and malicious activity, potentially leading to data breaches or ransomware attacks. Compromised snapshots can result in data loss, regulatory non-compliance, and reputational damage. Restricting access to only monitored and authorized accounts ensures data confidentiality and integrity. This best practice minimizes the attack surface and reduces the risk of unauthorized access to sensitive database information. Implement strict access control policies for RDS snapshots. Ensure only explicitly trusted and monitored cloud accounts have necessary permissions. Regularly review and audit snapshot access configurations, promptly removing access for unmonitored or unauthorized accounts. Employ strong authentication and authorization mechanisms for all cloud accounts.

## Remediation

Sign into the AWS console. In the console, select the specific region from region drop down on the top right corner, for which the alert is generated Navigate to the RDS service. Select the identified 'RDS Snapshot' under the 'Snapshots' in the left hand menu. Under the tab 'Snapshot Actions', selection the option 'Share Snapshot'. Review and delete the AWS Accounts which should not have read access.
