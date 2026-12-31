# AWS RDS cluster encryption in transit is not configured
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: RDS_DATABASE_CLUSTER
Clouds: AWS
FID: 60000873
FType: AWS RDS cluster encryption in transit is not configured
GenFinding: yes
Tactic: TA0040 (TA0040)
Tech: T1486 (T1486)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-rds-cluster-encryption-in-transit-is-not-configured

## Description

AWS RDS database clusters lacking encryption in transit are vulnerable to data breaches. This misconfiguration affects MySQL, PostgreSQL, and Aurora clusters, exposing sensitive data during network transmission. The service involves configuring encryption ('encryption in transit') for RDS clusters. Failing to do so leaves data exposed to interception while traveling between applications and the database. Attackers can easily eavesdrop on network traffic, potentially gaining unauthorized access and compromising confidential information. The impact of this misconfiguration is significant, leading to data breaches, regulatory fines, and reputational damage. Encrypting data in transit is crucial for protecting sensitive information and maintaining compliance. It ensures data confidentiality, even if network traffic is intercepted. To mitigate this risk, Implement encryption in transit for all RDS clusters. Regularly audit the configuration to ensure all clusters are properly encrypted. Utilize the AWS Management Console or CloudFormation to enable encryption, specifying the desired encryption method. Restrict access to the database using network security groups and only allow trusted IPs to connect.

## Remediation

Manual steps: RDS Database Cluster - Manual remediation steps: To enable the in-transit encryption feature for your Amazon RDS cluster, perform the following actions: Default cluster parameter groups for RDS DB clusters cannot be modified. Therefore, you must create a custom parameter group, modify it, and then attach it to your RDS for Cluster. Changes to parameters in a customer-created DB cluster parameter group are applied to all DB clusters that are associated with the DB cluster parameter group. Follow the below links to create and associate a DB parameter group with a DB cluster, To Create a DB cluster parameter group, refer to the below link https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithDBClusterParamGroups.html#USER_WorkingWithParamGroups.CreatingCluster To Modifying parameters in a DB cluster parameter group, Sign in to the AWS Management Console and open the Amazon RDS console at https://console.aws.amazon.com/rds/. In the navigation pane, choose 'Parameter Groups'. In the list, choose the parameter group that is associated with the reported RDS DB Cluster. For Parameter group actions, choose 'Edit'. Change the values of the parameters that you want to modify. You can scroll through the parameters using the arrow keys at the top right of the dialog box. In the 'Modifiable parameters' section, enter 'rds.force_ssl' in the Filter Parameters search box for PostgreSQL and Aurora PostgreSQL databases, and type 'require_secure_transport' in the search box for MySQL and Aurora MySQL databases. For the 'rds.force_ssl' database parameter, enter '1' in the Value configuration box to enable the Transport Encryption feature. or For the 'require_secure_transport' parameter, enter '1' for MySQL Databases or 'ON' for Aurora MySQL databases based on allowed values in the Value configuration box to enable the Transport Encryption feature. Choose Save changes. Reboot the primary (writer) DB instance in the cluster to apply the changes to it. Then reboot the reader DB instances to apply the changes to them.
