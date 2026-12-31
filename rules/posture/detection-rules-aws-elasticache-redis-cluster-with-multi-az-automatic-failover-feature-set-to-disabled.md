# AWS ElastiCache Redis cluster with Multi-AZ Automatic Failover feature set to disabled
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AMAZON_ELASTICACHE_REPLICATION_GROUP
Clouds: AWS
FID: 60000159
FType: AWS ElastiCache Redis cluster with Multi-AZ Automatic Failover feature set to disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-elasticache-redis-cluster-with-multi-az-automatic-failover-feature-set-to-disabled

## Description

AWS ElastiCache Redis clusters lacking Multi-AZ automatic failover are susceptible to single points of failure. ElastiCache Redis clusters utilize the Multi-AZ feature to enhance availability and resilience. Disabling this setting removes the automatic failover capability provided by a read replica in a separate Availability Zone. Without failover, a primary node outage causes complete cluster unavailability, impacting application functionality and potentially leading to data loss or service disruption. An attacker exploiting a primary node vulnerability could trigger this outage. The impact of this misconfiguration includes application downtime, data loss, and potential service disruption. Maintaining high availability is critical for business continuity and application resilience. Enabling Multi-AZ automatic failover ensures continued operation even during primary node failures, preventing significant business impact. To mitigate this, enable Multi-AZ automatic failover for all ElastiCache Redis clusters. Ensure at least one read replica exists and that the cache node type supports this feature (excluding T1 and T2). Regularly review cluster configurations to ensure the setting remains enabled and that the health of both the primary and replica nodes are monitored.

## Remediation

Manual steps: Amazon ElastiCache Replication Group - Manual remediation steps: Sign in to the AWS Management Console and open the ElastiCache console at https://console.aws.amazon.com/elasticache/. From the list in the upper-right corner, choose the AWS Region where the cluster that you want to modify is located. In the navigation pane, choose the 'Redis OSS caches' under 'Resources' In the list of clusters, for the cluster that is reported, choose its name. Choose Actions and then choose Modify. The Modify Cluster window appears, Under 'Location' section check on the 'Enable' for the 'Auto-failover'. Click on the 'Preview changes'. on the 'Schedule modifications' section select the 'Apply immediately' according to your requirement. Click on 'Modify' to save changes.
