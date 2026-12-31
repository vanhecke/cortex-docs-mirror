# AWS Neptune Cluster not configured with IAM authentication
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AMAZON_NEPTUNE_DATABASE_CLUSTER
Clouds: AWS
FID: 60000715
FType: AWS Neptune Cluster not configured with IAM authentication
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-neptune-cluster-not-configured-with-iam-authentication

## Description

AWS Neptune clusters lacking IAM authentication are susceptible to unauthorized access and data breaches. This misconfiguration allows attackers to connect using readily available credentials, bypassing IAM's robust security features. Neptune clusters without IAM authentication rely on less secure methods for user authentication, typically requiring database credentials directly within the application code or configuration. This practice exposes sensitive credentials to potential compromise through various attack vectors such as compromised servers or code leaks. Without IAM, the cluster lacks centralized access control, increasing the attack surface and hindering security auditing capabilities. The impact of this misconfiguration includes unauthorized data access, modification, or exfiltration, potentially leading to data breaches, regulatory non-compliance, and reputational damage. Implementing IAM authentication provides centralized access management, enforcing strong authentication and encryption for all connections, significantly reducing the risk of unauthorized access. To mitigate this risk, enforce IAM authentication on all AWS Neptune clusters. Regularly review and audit access permissions associated with IAM roles used to connect to Neptune. Consider implementing least privilege access control principles by assigning only necessary 'iam:PassRole' permissions to roles that require access to the database. Utilize CloudTrail for auditing and monitoring access attempts to Neptune clusters.

## Remediation

Manual steps: Amazon Neptune Database Cluster - Manual remediation steps: To enable IAM authentication for AWS Neptune cluster follow the steps mentioned in below URL: https://docs.aws.amazon.com/neptune/latest/userguide/iam-auth-enable.html
