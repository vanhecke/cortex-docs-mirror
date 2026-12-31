# AWS RDS cluster not configured with IAM authentication
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: RDS_DATABASE_CLUSTER
Clouds: AWS
FID: 60000591
FType: AWS RDS cluster not configured with IAM authentication
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-rds-cluster-not-configured-with-iam-authentication

## Description

RDS clusters lacking IAM authentication are vulnerable to credential theft and unauthorized access. This misconfiguration exposes database credentials, potentially leading to data breaches or malicious activity. Amazon RDS offers IAM database authentication, a security best practice that eliminates the need to store database credentials directly within the cluster. Without IAM authentication, attackers could exploit exposed credentials to gain unauthorized access, potentially leading to data exfiltration, modification, or deletion. The lack of encryption in transit further exacerbates this risk. The impact of this misconfiguration includes data breaches, unauthorized database access, and potential regulatory non-compliance. Implementing IAM authentication enhances security by centrally managing database access and eliminating the risk associated with storing sensitive credentials directly within the database. It also provides encryption for network traffic. To mitigate this risk, enable IAM database authentication for all RDS clusters. Regularly review and update IAM policies to ensure least privilege access. Monitor access logs for suspicious activity and consider implementing additional security controls, such as network segmentation and intrusion detection systems. For details: https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/UsingWithRDS.IAMDBAuth.html

## Remediation

Manual steps: RDS Database Cluster - Manual remediation steps: To enable IAM authentication on your RDS cluster follow the below mentioned URL: https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/UsingWithRDS.IAMDBAuth.Enabling.html
