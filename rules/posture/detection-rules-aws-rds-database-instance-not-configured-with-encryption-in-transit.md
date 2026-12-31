# AWS RDS database instance not configured with encryption in transit
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: RDS_DATABASE_INSTANCE
Clouds: AWS
FID: 60000863
FType: AWS RDS database instance not configured with encryption in transit
GenFinding: yes
Tactic: TA0040 (TA0040)
Tech: T1486 (T1486)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-rds-database-instance-not-configured-with-encryption-in-transit

## Description

AWS RDS database instances lacking encryption in transit pose a significant security risk. Sensitive data transmitted between applications and the database is exposed to interception during network transit. The service involves configuring encryption in transit for all AWS RDS database instances, including MySQL, SQL Server, PostgreSQL, MariaDB, and DB2. Failure to enable this setting exposes data to eavesdropping and man-in-the-middle attacks, potentially leading to unauthorized access and data breaches. A misconfiguration could result in the exposure of sensitive data, compromising confidentiality, integrity, and availability. Encrypting data in transit ensures data remains protected even if intercepted, thus minimizing the impact of potential breaches. Implement encryption in transit for all RDS instances by enabling TLS/SSL connections. Regularly review and audit the encryption settings to ensure continued protection. Use strong encryption algorithms and update encryption protocols as needed.

## Remediation

Manual steps: RDS Database Instance - Manual remediation steps: To enable the in-transit encryption feature for your Amazon RDS databases, perform the following actions: Default parameter groups for RDS DB instances cannot be modified. Therefore, you must create a custom parameter group, modify it, and then attach it to your RDS for DB instances. Changes to parameters in a customer-created DB parameter group are applied to all DB instances that are associated with the DB parameter group. Follow the below links to create and associate a DB parameter group with a DB instance, To Create a DB parameter group, refer to the below link https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithDBInstanceParamGroups.html#USER_WorkingWithParamGroups.Creating To Associating a DB parameter group with a DB instance, refer the below link https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithDBInstanceParamGroups.html#USER_WorkingWithParamGroups.Associating To Modifying parameters in a DB parameter group, Sign in to the AWS Management Console and open the Amazon RDS console at https://console.aws.amazon.com/rds/. In the navigation pane, choose 'Parameter Groups'. In the list, choose the parameter group that is associated with the RDS instance. For Parameter group actions, choose 'Edit'. Change the values of the parameters that you want to modify. You can scroll through the parameters using the arrow keys at the top right of the dialog box. In the 'Modifiable parameters' section, enter 'rds.force_ssl' in the Filter Parameters search box for SQL Server and PostgreSQL databases, and type 'require_secure_transport' in the search box for MySQL and MariaDB databases and type DB2COMM for DB2 databases. For the 'rds.force_ssl' database parameter, enter '1' in the Value configuration box to enable the Transport Encryption feature. or For the 'require_secure_transport' parameter, enter '1' in the Value configuration box to enable the Transport Encryption feature. or For the 'DB2COMM' parameter, enter 'SSL' in the Value box based on the allowed values to enable Transport Encryption. Choose Save changes.
