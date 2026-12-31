# AWS ElastiCache Redis cluster with encryption for data at rest disabled
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AMAZON_ELASTICACHE_REPLICATION_GROUP
Clouds: AWS
FID: 60000158
FType: AWS ElastiCache Redis cluster with encryption for data at rest disabled
GenFinding: yes
Tactic: TA0040 (TA0040)
Tech: T1486 (T1486)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-elasticache-redis-cluster-with-encryption-for-data-at-rest-disabled

## Description

AWS ElastiCache Redis clusters lacking encryption at rest are vulnerable to data breaches. Unauthorized access to persistent storage could expose sensitive data stored within the cluster. ElastiCache Redis clusters store data in persistent storage. Disabling encryption at rest leaves this data vulnerable to unauthorized access if the underlying storage is compromised. Attackers could gain access to sensitive data stored in the cluster, leading to data breaches and potential regulatory violations. The impact of this misconfiguration includes exposure of sensitive data stored within the ElastiCache cluster. Implementing encryption at rest ensures that even if the underlying storage is compromised, the data remains unreadable without the appropriate decryption keys, protecting sensitive information and maintaining compliance. To mitigate this, ensure that encryption at rest is enabled for all ElastiCache Redis clusters. Regularly review cluster configurations to verify that encryption remains active. Employ strong key management practices for encryption keys to prevent unauthorized decryption.

## Remediation

Manual steps: Amazon ElastiCache Replication Group - Manual remediation steps: AWS ElastiCache Redis cluster at-rest encryption can be set only at the time of the creation of the cluster. So to fix this alert, create a new cluster with at-rest encryption, then migrate all required ElastiCache Redis cluster data from the reported ElastiCache Redis cluster to this newly created cluster and delete reported ElastiCache Redis cluster. To create new ElastiCache Redis cluster with at-rest encryption set, perform the following: Sign into the AWS console In the console, select the specific region from region drop down on the top right corner, for which the alert is generated Navigate to ElastiCache Dashboard Click on Redis Click on 'Create' button On the 'Create your Amazon ElastiCache cluster' page, Select 'Redis' cache engine type. Enter a name for the new cache cluster Select Redis engine version from 'Engine version compatibility' dropdown list. Note: As of July 2018, In-transit encryption can be enabled only for AWS ElastiCache clusters with Redis engine version 3.2.6 and 4.0.10. Click on 'Advanced Redis settings' to expand the cluster advanced settings panel Select 'Encryption at-rest' checkbox to enable encryption along with other necessary parameters Click on 'Create' button to launch your new ElastiCache Redis cluster To delete reported ElastiCache Redis cluster, perform the following: Sign into the AWS console In the console, select the specific region from region drop down on the top right corner, for which the alert is generated Navigate to ElastiCache Dashboard Click on Redis Select reported Redis cluster Click on 'Delete' button In the 'Delete Cluster' dialog box, if you want a backup for your cluster select 'Yes' from the 'Create final backup' dropdown menu, provide a name for the cluster backup, then click on 'Delete'.
