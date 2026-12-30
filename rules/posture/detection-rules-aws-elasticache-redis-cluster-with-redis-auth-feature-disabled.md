# AWS ElastiCache Redis cluster with Redis AUTH feature disabled

ID: posture/detection-rules-aws-elasticache-redis-cluster-with-redis-auth-feature-disabled
Severity: Medium
Type: Detection
MITRE: T1685 (T1685) (T1685)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

ElastiCache Redis clusters lacking Redis AUTH enable unauthorized access to sensitive data stored within the cluster. AWS ElastiCache is a managed Redis service. Disabling the Redis AUTH feature removes password authentication, allowing any entity with network access to execute commands and potentially access or modify data. This exposes the cluster to unauthorized access, data breaches, and malicious activities such as data exfiltration or service disruption. A misconfiguration resulting in disabled 'AUTH' leaves sensitive data vulnerable to attackers. Maintaining strong authentication is crucial for data confidentiality and integrity. Unauthorized access can lead to significant data loss, reputational damage, and regulatory fines. Implement and enforce the use of 'AUTH' on all ElastiCache Redis clusters. Regularly review cluster configurations to ensure 'AUTH' remains enabled and strong passwords are utilized. Restrict network access to the cluster using security groups or network ACLs to only trusted IP addresses.

## Response

Manual steps: Amazon ElastiCache Replication Group - Manual remediation steps: Kindly follow the doc to enable redis auth feature : https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/auth.html
