# AWS Secrets Manager secret not configured to rotate within 90 days
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_SECRETS_MANAGER_SECRET
Clouds: AWS
FID: 60001449
FType: AWS Secrets Manager secret not configured to rotate within 90 days
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-secrets-manager-secret-not-configured-to-rotate-within-90-days

## Description

AWS Secrets Manager secrets not configured for automatic rotation within 90 days pose a significant security risk. Failure to rotate secrets regularly leaves them vulnerable to compromise over extended periods. AWS Secrets Manager allows for the automatic rotation of secrets, a crucial security setting. Without this configuration, secrets remain static, increasing the window of opportunity for attackers to exploit compromised credentials. This increases the likelihood of data breaches and unauthorized access. The impact of this misconfiguration includes prolonged exposure to potential attacks, leading to data breaches, account compromises, and significant financial losses. Implementing automatic rotation minimizes the impact of compromised credentials, as rotated secrets limit the duration of access for attackers. To mitigate this risk, configure automatic rotation for all secrets within AWS Secrets Manager to rotate at least every 90 days. This reduces the risk of attackers using compromised secrets and improves overall security posture. Regularly review and update rotation schedules as needed to maintain optimal security.

## Remediation

Manual steps: AWS Secrets Manager Secret - Manual remediation steps: To set up automatic rotation for Amazon RDS, Amazon Aurora, Amazon Redshift, or Amazon DocumentDB secrets, refer to the below link: https://docs.aws.amazon.com/secretsmanager/latest/userguide/rotate-secrets_turn-on-for-db.html To set up automatic rotation for non-database AWS Secrets Manager secrets, refer to the below link: https://docs.aws.amazon.com/secretsmanager/latest/userguide/rotate-secrets_turn-on-for-other.html
