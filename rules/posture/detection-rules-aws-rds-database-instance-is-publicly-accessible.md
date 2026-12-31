# AWS RDS database instance is publicly accessible
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: RDS_DATABASE_INSTANCE
Clouds: AWS
FID: 60000078
FType: AWS RDS database instance is publicly accessible
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1190 (T1190)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-rds-database-instance-is-publicly-accessible

## Description

Publicly accessible Amazon RDS database instances pose a significant security risk. These instances are directly exposed to the internet, bypassing any network security controls. Amazon RDS offers a configuration setting to control public accessibility for database instances. Disabling public accessibility ensures that only authorized internal systems can connect. Failure to disable this setting exposes the database to unauthorized access, potentially leading to data breaches, unauthorized modifications, or complete database compromise by malicious actors leveraging untrusted IPs. The impact of this misconfiguration includes data loss, unauthorized data modification, and potential regulatory fines for non-compliance. Maintaining strong database security is crucial for data integrity and business continuity. Restricting access to only trusted internal networks significantly reduces the attack surface. To mitigate this, ensure all RDS database instances have public accessibility explicitly disabled. Regularly review and audit the public accessibility settings of all RDS instances. Implement strong network security controls, such as security groups and network ACLs, to further restrict access even if public accessibility is mistakenly enabled.

## Remediation

Manual steps: RDS Database Instance - This remediation plan addresses the security issue of a publicly accessible AWS RDS database instance. Publicly accessible database instances pose a significant risk to data integrity and security. This plan will guide you through the steps to restrict public access to your RDS instance, enhancing its security: Access the AWS Console: Log in to your AWS account and navigate to the AWS Management Console. Select the Region: From the region dropdown menu in the top right corner of the console, choose the region where the affected RDS instance is located. This region is specified in the alert you received. Navigate to RDS: In the AWS console, locate and select the 'Aurora and RDS' service. Identify the Instance: In the left navigation pane, click on 'Databases'. From the list of databases, locate and click on the DB identifier (name) of the specific RDS instance mentioned in the alert. Modify Instance Settings: Click on the 'Modify' button to access the instance configuration settings. Restrict Public Accessibility: Under the 'Connectivity' section expand to 'Additional configuration', locate the 'Public access' setting. Change the value to 'Not publicly accessible' to disable public access to the instance. Continue and Apply Changes: Click on 'Continue' to proceed to the next step. Select the desired 'Schedule modifications' option and click on 'Modify DB Instance' to apply the changes. Note: Carefully review and test these steps before implementing them in your production environment. Modifying RDS instance settings can impact your application's functionality. Ensure you have a backup plan in place before making any changes. CLI code: RDS Database Instance - This command modifies the RDS instance identified by '${entity}' to disable public accessibility. The '--apply-immediately' flag ensures the change takes effect immediately: aws rds modify-db-instance --db-instance-identifier ${entity} --no-publicly-accessible --apply-immediately --region ${entity} Terraform code: RDS Database Instance - This Terraform code snippet modifies the 'publicly_accessible' attribute of the existing 'aws_db_instance' resource to 'false', effectively making the RDS database instance inaccessible from the public internet. This addresses the policy violation by ensuring that the database instance is not publicly accessible, enhancing its security: resource "aws_db_instance" "default" { # ... other configuration ... publicly_accessible = false }
