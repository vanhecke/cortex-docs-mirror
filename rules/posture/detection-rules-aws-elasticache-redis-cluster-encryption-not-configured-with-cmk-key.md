# AWS ElastiCache Redis cluster encryption not configured with CMK key
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AMAZON_ELASTICACHE_REPLICATION_GROUP
Clouds: AWS
FID: 60000565
FType: AWS ElastiCache Redis cluster encryption not configured with CMK key
GenFinding: yes
Tactic: TA0009 (TA0009)
Tech: T1530 (T1530)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-elasticache-redis-cluster-encryption-not-configured-with-cmk-key

## Description

ElastiCache Redis clusters lacking encryption with a Customer Managed Key (CMK) represent a significant security risk. Relying on default keys poses a security risk as it offers less control, potentially granting broader access than intended and limiting your ability to track key usage. AWS ElastiCache Redis clusters store sensitive data; encrypting them with a CMK enhances security. Failure to use a CMK limits control over key rotation, deletion, and access management. An attacker gaining access to the default KMS key could decrypt and exfiltrate sensitive data stored in the Redis cluster. Data breaches resulting from this misconfiguration could expose confidential information, leading to regulatory fines, reputational damage, and financial losses. Using a CMK enables granular control over key lifecycle and access, mitigating these risks by aligning key management with organizational security policies. Implement a policy mandating all ElastiCache Redis clusters use a CMK for encryption. Regularly audit cluster configurations to ensure compliance. Establish a robust key rotation schedule for the CMK. Restrict access to the CMK through IAM policies, limiting its use only to authorized personnel and systems.

## Remediation

Manual steps: Amazon ElastiCache Replication Group - Manual remediation steps: To encrypt your ElastiCache Redis cluster with CMK follow below mentioned URL: https://docs.aws.amazon.com/AmazonElastiCache/latest/red-ug/at-rest-encryption.html#at-reset-encryption-enable-existing-cluster
