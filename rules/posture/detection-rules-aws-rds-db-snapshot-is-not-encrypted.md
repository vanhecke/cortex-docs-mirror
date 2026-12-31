# AWS RDS DB snapshot is not encrypted
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: RDS_DATABASE_SNAPSHOT
Clouds: AWS
FID: 60000382
FType: AWS RDS DB snapshot is not encrypted
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-rds-db-snapshot-is-not-encrypted

## Description

Unencrypted AWS RDS DB snapshots expose sensitive data to unauthorized access. Leaving RDS DB snapshots unencrypted increases the risk of data breaches if the storage is compromised. AWS RDS offers server-side encryption for database snapshots using either AWS managed keys ('aws:kms') or customer managed keys ('customer:kms'). Failure to enable encryption at rest leaves sensitive data vulnerable to theft or unauthorized modification. Attackers could potentially gain access to unencrypted snapshots, leading to data exfiltration or ransomware attacks. The impact of this misconfiguration is the potential exposure of sensitive data, resulting in significant financial losses, regulatory fines, and reputational damage. Encryption at rest ensures data confidentiality, even if the underlying storage is compromised. Implementing encryption provides a critical layer of security. To mitigate this, ensure all RDS DB snapshots are encrypted using either 'aws:kms' or 'customer:kms'. Regularly review and audit your RDS configurations to identify and remediate any unencrypted snapshots. Implement a strong key management strategy and rotate encryption keys periodically.

## Remediation

You can encrypt a copy of an unencrypted snapshot. This way, you can quickly add encryption to a previously unencrypted DB instance. Follow below steps to encrypt a copy of an unencrypted snapshot: Log in to the AWS Console. In the console, select the specific region from region drop down on the top right corner, for which the alert is generated. Navigate to 'RDS' dashboard from 'Services' dropdown. Click on 'Snapshot' from left menu. Select the alerted snapshot From 'Action' dropdown, select 'Copy Snapshot' In 'Settings' section, from 'Destination Region' select a region, Provide an identifier for the new snapshot in field 'New DB Snapshot Identifier' 9.In 'Encryption' section, select 'Enable Encryption' Select a master key for encryption from the dropdown 'Master key'. Click on 'Copy Snapshot'. The source snapshot needs to be removed once the copy is available. Note: If you delete a source snapshot before the target snapshot becomes available, the snapshot copy may fail. Verify that the target snapshot has a status of AVAILABLE before you delete a source snapshot.
