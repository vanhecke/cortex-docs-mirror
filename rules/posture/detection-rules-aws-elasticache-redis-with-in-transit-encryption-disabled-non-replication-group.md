# AWS ElastiCache Redis with in-transit encryption disabled (Non-replication group)
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AMAZON_ELASTICACHE_CLUSTER
Clouds: AWS
FID: 60000598
FType: AWS ElastiCache Redis with in-transit encryption disabled (Non-replication group)
GenFinding: yes
Tactic: TA0040 (TA0040)
Tech: T1486 (T1486)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-elasticache-redis-with-in-transit-encryption-disabled-non-replication-group

## Description

ElastiCache Redis instances in non-replication groups lacking in-transit encryption are vulnerable to data breaches. AWS ElastiCache Redis allows for in-transit encryption, protecting data as it moves between clients and the cache server. Disabling this setting exposes sensitive data during transmission to eavesdropping or man-in-the-middle attacks. Attackers could intercept and decrypt unencrypted data, compromising sensitive information. The impact of this misconfiguration is unauthorized access to sensitive data stored in ElastiCache Redis, leading to data breaches, regulatory violations, and reputational damage. In-transit encryption is a crucial security control, providing confidentiality and integrity of data at rest and in transit. To mitigate this risk, ensure that in-transit encryption is enabled for all ElastiCache Redis instances, regardless of whether they are in a replication group. Regularly review and audit ElastiCache configurations to maintain this best practice. Implement robust monitoring to detect any changes to encryption settings and to alert on any unusual network activity.

## Remediation

Manual steps: Amazon ElastiCache Cluster - Manual remediation steps: AWS ElastiCache Redis in-transit encryption can be set, only at the time of creation. So to resolve this alert, create a new cluster with in-transit encryption enabled, then migrate all required ElastiCache Redis cluster data from the reported ElastiCache Redis cluster to this newly created cluster and delete reported ElastiCache Redis cluster. To create new ElastiCache Redis cluster with In-transit encryption set, perform the following: Sign into the AWS console In the console, select the specific region from region drop down on the top right corner, for which the alert is generated Navigate to ElastiCache Dashboard Click on Redis Click on 'Create' button On the 'Create your Amazon ElastiCache cluster' page, Select 'Redis' cache engine type. Enter a name for the new cache cluster Select Redis engine version from 'Engine version compatibility' dropdown list. Note: As of July 2018, In-transit encryption can be enabled only for AWS ElastiCache clusters with Redis engine version 3.2.6 and 4.0.10. Click on 'Advanced Redis settings' to expand the cluster advanced settings panel Select 'Encryption in-transit' checkbox to enable encryption along with other necessary parameters Click on 'Create' button to launch your new ElastiCache Redis cluster To delete reported ElastiCache Redis cluster, perform the following: Sign into the AWS console In the console, select the specific region from region drop down on the top right corner, for which the alert is generated Navigate to ElastiCache Dashboard Click on Redis Select reported Redis cluster Click on 'Delete' button In the 'Delete Cluster' dialog box, if you want a backup for your cluster select 'Yes' from the 'Create final backup' dropdown menu, provide a name for the cluster backup, then click on 'Delete'.
