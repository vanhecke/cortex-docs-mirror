# AWS RDS cluster not configured with IAM authentication

ID: posture/detection-rules-aws-rds-cluster-not-configured-with-iam-authentication
Severity: Medium
Type: Detection
MITRE: T1685 (T1685) (T1685)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

RDS clusters lacking IAM authentication are vulnerable to credential theft and unauthorized access. This misconfiguration exposes database credentials, potentially leading to data breaches or malicious activity. Amazon RDS offers IAM database authentication, a security best practice that eliminates the need to store database credentials directly within the cluster. Without IAM authentication, attackers could exploit exposed credentials to gain unauthorized access, potentially leading to data exfiltration, modification, or deletion. The lack of encryption in transit further exacerbates this risk. The impact of this misconfiguration includes data breaches, unauthorized database access, and potential regulatory non-compliance. Implementing IAM authentication enhances security by centrally managing database access and eliminating the risk associated with storing sensitive credentials directly within the database. It also provides encryption for network traffic. To mitigate this risk, enable IAM database authentication for all RDS clusters. Regularly review and update IAM policies to ensure least privilege access. Monitor access logs for suspicious activity and consider implementing additional security controls, such as network segmentation and intrusion detection systems. For details: https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/UsingWithRDS.IAMDBAuth.html

## Response

Manual steps: RDS Database Cluster - Manual remediation steps: To enable IAM authentication on your RDS cluster follow the below mentioned URL: https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/UsingWithRDS.IAMDBAuth.Enabling.html
