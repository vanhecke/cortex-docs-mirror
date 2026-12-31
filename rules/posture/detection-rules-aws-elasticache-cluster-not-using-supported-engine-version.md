# AWS ElastiCache cluster not using supported engine version
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AMAZON_ELASTICACHE_CLUSTER
Clouds: AWS
FID: 60000957
FType: AWS ElastiCache cluster not using supported engine version
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-elasticache-cluster-not-using-supported-engine-version

## Description

AWS ElastiCache engine using the outdated versions pose significant security risks. An ElastiCache cluster running an unsupported engine version lacks critical security patches and updates, increasing the risk of exploitation. AWS ElastiCache offers Redis and Memcached in-memory data stores. Using unsupported engine versions introduces several security risks. Outdated software may contain known vulnerabilities that attackers can exploit to gain unauthorized access or disrupt services. This could lead to data breaches, service outages, and compliance violations. The impact of this misconfiguration includes data breaches, denial-of-service attacks, and non-compliance with security standards. Maintaining up-to-date engine versions is crucial for ensuring the security and stability of the ElastiCache cluster. Regular updates provide the latest security patches and performance improvements. To mitigate this risk, regularly update your ElastiCache clusters to the latest supported engine versions. Implement automated patching mechanisms to ensure timely updates. Monitor AWS security bulletins for critical updates impacting ElastiCache and apply them promptly.

## Remediation

To Upgrade the AWS ElastiCache cluster perform the following actions: Sign into the AWS console In the console, select the specific region from region drop down on the top right corner, for which the alert is generated Navigate to ElastiCache Dashboard Click on 'Redis caches' under the 'Resources' section Select reported Redis cluster Click on 'Modify' button In the 'Modify Cluster' dialog box, Under the 'Cluster settings' section Select 'Engine version' from the drop down according to your requirements. select 'Parameter groups' family that is compatible with the new engine version. Click on 'Preview Changes' Select Yes checkbox under 'Apply Immediately' , to apply the configuration changes immediately. If Apply Immediately is not selected, the changes will be processed during the next maintenance window. Click on 'Modify'
