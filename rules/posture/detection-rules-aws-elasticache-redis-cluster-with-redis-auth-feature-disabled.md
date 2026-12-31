# AWS ElastiCache Redis cluster with Redis AUTH feature disabled
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AMAZON_ELASTICACHE_REPLICATION_GROUP
Clouds: AWS
FID: 60000162
FType: AWS ElastiCache Redis cluster with Redis AUTH feature disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-elasticache-redis-cluster-with-redis-auth-feature-disabled

## Description

ElastiCache Redis clusters lacking Redis AUTH enable unauthorized access to sensitive data stored within the cluster. AWS ElastiCache is a managed Redis service. Disabling the Redis AUTH feature removes password authentication, allowing any entity with network access to execute commands and potentially access or modify data. This exposes the cluster to unauthorized access, data breaches, and malicious activities such as data exfiltration or service disruption. A misconfiguration resulting in disabled 'AUTH' leaves sensitive data vulnerable to attackers. Maintaining strong authentication is crucial for data confidentiality and integrity. Unauthorized access can lead to significant data loss, reputational damage, and regulatory fines. Implement and enforce the use of 'AUTH' on all ElastiCache Redis clusters. Regularly review cluster configurations to ensure 'AUTH' remains enabled and strong passwords are utilized. Restrict network access to the cluster using security groups or network ACLs to only trusted IP addresses.

## Remediation

Manual steps: Amazon ElastiCache Replication Group - Manual remediation steps: Kindly follow the doc to enable redis auth feature : https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/auth.html
