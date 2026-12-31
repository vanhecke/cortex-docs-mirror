# AWS ElastiCache Redis cluster with in-transit encryption disabled (Replication group)
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AMAZON_ELASTICACHE_REPLICATION_GROUP
Clouds: AWS
FID: 60000157
FType: AWS ElastiCache Redis cluster with in-transit encryption disabled (Replication group)
GenFinding: yes
Tactic: TA0009 (TA0009)
Tech: T1530 (T1530)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-elasticache-redis-cluster-with-in-transit-encryption-disabled-replication-group

## Description

ElastiCache Redis replication groups lacking in-transit encryption expose sensitive data during network transmission. AWS ElastiCache Redis replication groups utilize multiple nodes for data redundancy and high availability. Disabling in-transit encryption leaves data vulnerable to eavesdropping and interception by malicious actors during communication between these nodes and clients. Compromised data could lead to data breaches, unauthorized access, and potential regulatory non-compliance. The impact of this misconfiguration includes exposure of sensitive data stored within the ElastiCache Redis cluster to attackers. Maintaining data confidentiality requires securing data in transit, preventing unauthorized access and maintaining data integrity. Implementing in-transit encryption is a critical security control for protecting sensitive data within the cluster. To mitigate this risk, enable in-transit encryption for all ElastiCache Redis replication groups. Regularly review and audit the encryption settings to ensure continued protection of sensitive data.

## Remediation

Manual steps: Amazon ElastiCache Replication Group - Manual remediation steps: To Modify the in-transit encryption setting, for an existing cluster, is supported on replication groups running Valkey 7.2 and later, and Redis OSS version 7 and later. Enabling encryption in transit, is a two-step process, you must first set the transit encryption mode to preferred. This mode allows your Valkey or Redis OSS clients to connect using both encrypted and unencrypted connections. After you migrate all your Valkey or Redis OSS clients to use encrypted connections, you can then modify your cluster configuration to set the transit encryption mode to required. Setting the transit encryption mode to required will drop all unencrypted connections and will allow encrypted connections only. To Set your Transit encryption mode to Preferred: Sign in to the AWS Management Console and open the Amazon ElastiCache console at https://console.aws.amazon.com/elasticache/. Choose Valkey caches or Redis OSS caches from the ElastiCache Resources listed on the navigation pane, present on the left hand. Choose the cache you want to update. Choose the Actions dropdown, then choose Modify. Choose Enable under Encryption in transit in the Security section. Choose Preferred as the Transit encryption mode. Choose Preview changes and save your changes. After you migrate all your Valkey or Redis OSS clients to use encrypted connections: To Set your Transit encryption mode to Required: Sign in to the AWS Management Console and open the Amazon ElastiCache console at https://console.aws.amazon.com/elasticache/. Choose Valkey caches or Redis OSS caches from the ElastiCache Resources listed on the navigation pane, present on the left hand. Choose the cache you want to update. Choose the Actions dropdown, then choose Modify. Choose Required as the Transit encryption mode, in the Security section. Choose Preview changes and save your changes. To enable in-transit encryption on existing ElastiCache for Redis clusters (versions 3.2.6 and all 6.x versions), you must recreate the cluster, once the new encrypted resource is created and then migrate all required ElastiCache Redis cluster data from the reported ElastiCache Redis cluster to this newly created cluster and delete reported ElastiCache Redis cluster. To create new ElastiCache Redis cluster with In-transit encryption set, refer to the url https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/Clusters.Create.html#Clusters.Create.CON.RedisCluster To delete reported ElastiCache Redis cluster, refer to the url https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/Clusters.Delete.html
