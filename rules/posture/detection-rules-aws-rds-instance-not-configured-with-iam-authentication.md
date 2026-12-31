# AWS RDS instance not configured with IAM authentication
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: RDS_DATABASE_INSTANCE
Clouds: AWS
FID: 60000592
FType: AWS RDS instance not configured with IAM authentication
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-rds-instance-not-configured-with-iam-authentication

## Description

AWS RDS instances lacking IAM authentication are susceptible to credential compromise. This misconfiguration exposes database credentials stored within the instance, increasing the risk of unauthorized access. IAM authentication eliminates the need to store database credentials directly within the RDS instance. Without it, attackers who gain access to the instance, through various means such as exploiting other misconfigurations or vulnerabilities, can directly access database credentials. This compromises data confidentiality, integrity, and availability. A successful attack could lead to data breaches, data modification, or complete denial of service. Implementing IAM authentication enhances security by centralizing credential management and enforcing least privilege access. It reduces the attack surface and strengthens overall database security posture. To mitigate this risk, enable IAM authentication for all RDS instances supporting it (MySQL and PostgreSQL). Regularly review and update IAM roles and policies associated with database access. Ensure only necessary users and applications have the required access permissions. Implement multi-factor authentication (MFA) for all IAM users accessing the database. NOTE: IAM database authentication works only with MySQL and PostgreSQL. IAM database authentication is not available on all database engines; please refer https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.IAMDBAuth.html#UsingWithRDS.IAMDBAuth. Availability for available versions.

## Remediation

Manual steps: RDS Database Instance - Manual remediation steps: To enable IAM authentication follow the below mentioned URL: https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.IAMDBAuth.Enabling.html
