# AWS RDS database not encrypted using Customer Managed Key
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: RDS_DATABASE_INSTANCE
Clouds: AWS
FID: 60000219
FType: AWS RDS database not encrypted using Customer Managed Key
GenFinding: yes
Tactic: TA0040 (TA0040)
Tech: T1486 (T1486)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-rds-database-not-encrypted-using-customer-managed-key

## Description

Amazon Relational Database Service (RDS) instances lacking encryption with customer-managed keys present a significant security risk. Databases encrypted with default AWS-managed keys leave encryption key control with AWS, potentially hindering incident response and data recovery. AWS RDS offers server-side encryption using either AWS-managed or customer-managed keys. Using default keys simplifies initial setup but relinquishes control over the encryption keys, increasing the risk of data breaches and unauthorized access. An attacker gaining access to the AWS account could easily decrypt the database. Failure to use customer-managed keys for RDS encryption could lead to data loss, regulatory non-compliance, and reputational damage. Maintaining control of encryption keys ensures organizations can independently manage key rotation, access control, and lifecycle, reducing the blast radius of a compromise. Implement a policy mandating encryption of all RDS instances with customer-managed keys. Regularly review and audit key usage, access, and rotation. Employ strong key management practices, including proper key permissions and multi-factor authentication for key administrators.

## Remediation

Manual steps: RDS Database Instance - Manual remediation steps: Because you can set AWS RDS database encryption only during database creation, the process for resolving this alert requires you to create a new RDS database with a customer managed key for encryption, migrate the data from the reported database to this newly created database, and delete the RDS database identified in the alert. To create a new RDS database with encryption using a customer managed key: Log in to the AWS console. Select the region for which the alert was generated. Navigate to the Amazon RDS Dashboard. Select 'Create database'. On the 'Select engine' page, select 'Engine options' and 'Next'. On the 'Choose use case' page, select 'Use case' of database and 'Next'. On the 'Specify DB details' page, specify the database details you need and click 'Next'. Note: Amazon RDS encryption has some limitation on region and type instances. For Availability of Amazon RDS Encryption refer to: https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Overview.Encryption.html#Overview.Encryption.Availability On the 'Configure advanced settings' page, Under 'Encryption', select 'Enable encryption' and select the customer managed key [i.e. Other than (default)aws/rds] from 'Master key' dropdown list]. Select 'Create database'. To delete the RDS database that uses the default KMS keys, which triggered the alert: Log in to the AWS console Select the region for which the alert was generated. Navigate to the Amazon RDS Dashboard. Click on Instances, and select the reported RDS database. Select the 'Instance actions' drop-down and click 'Delete'. In the 'Delete' dialog, select the 'Create final snapshot?' checkbox, if you want a backup. Provide a name for the final snapshot, confirm deletion and select 'Delete'.
