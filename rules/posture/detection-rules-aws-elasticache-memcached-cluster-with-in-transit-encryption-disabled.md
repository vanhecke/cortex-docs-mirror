# AWS ElastiCache Memcached cluster with in-transit encryption disabled
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AMAZON_ELASTICACHE_CLUSTER
Clouds: AWS
FID: 60000728
FType: AWS ElastiCache Memcached cluster with in-transit encryption disabled
GenFinding: yes
Tactic: TA0009 (TA0009)
Tech: T1530 (T1530)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-elasticache-memcached-cluster-with-in-transit-encryption-disabled

## Description

AWS ElastiCache Memcached clusters lacking in-transit encryption are vulnerable to data breaches during network transmission. AWS ElastiCache Memcached clusters transmit data between clients and servers. Disabling in-transit encryption exposes this data to eavesdropping and man-in-the-middle attacks. Attackers can intercept sensitive data transmitted without encryption, potentially leading to data exfiltration or unauthorized access. The impact of this misconfiguration is the exposure of sensitive data traversing the network, leading to potential breaches of confidentiality and compliance violations. Implementing in-transit encryption ensures data confidentiality and integrity, protecting sensitive information from unauthorized access during transmission. To mitigate this risk, enable in-transit encryption for all ElastiCache Memcached clusters. This involves configuring the cluster settings to utilize TLS/SSL encryption. Regularly review and audit cluster configurations to ensure in-transit encryption remains enabled.

## Remediation

Manual steps: Amazon ElastiCache Cluster - Manual remediation steps: AWS ElastiCache Memcached in-transit encryption can be set, only at the time of creation. So to resolve this alert, create a new cluster with in-transit encryption enabled, then migrate all required ElastiCache Memcached cluster data from the reported ElastiCache Memcached cluster to this newly created cluster and delete reported ElastiCache Memcached cluster. To create new ElastiCache Memcached cluster with In-transit encryption set, perform the following: Sign into the AWS console In the console, select the specific region from region drop down on the top right corner, for which the alert is generated Navigate to ElastiCache Click on 'Memcached clusters' under 'Resources' Click on 'Create Memcached clusters' button On the 'Cluster settings' page, Enter a name for the new cache cluster Select Memcached engine version from 'Engine version' dropdown list Note: As of September 2022,In-transit encryption can be enabled only for AWS ElastiCache clusters with Memcached engine version 1.6.12 or later Enter the 'Subnet group settings' and click on 'Next' Under 'Security', Select 'Enable' checkbox under 'Encryption in transit' Fill in other necessary parameters Click on 'Create' button to launch your new ElastiCache Memcached cluster To delete reported ElastiCache Memcached cluster follow below given URL: https://docs.aws.amazon.com/AmazonElastiCache/latest/mem-ug/GettingStarted.DeleteCacheCluster.html
