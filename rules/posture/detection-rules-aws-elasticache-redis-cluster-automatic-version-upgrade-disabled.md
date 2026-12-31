# AWS ElastiCache Redis cluster automatic version upgrade disabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AMAZON_ELASTICACHE_CLUSTER
Clouds: AWS
FID: 60001450
FType: AWS ElastiCache Redis cluster automatic version upgrade disabled
GenFinding: yes
Tactic: TA0040 (TA0040)
Tech: T1486 (T1486)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-elasticache-redis-cluster-automatic-version-upgrade-disabled

## Description

AWS ElastiCache Redis clusters without automatic minor version upgrades are vulnerable to security risks. Disabling this feature leaves clusters susceptible to exploits and compromises due to outdated software. ElastiCache Redis clusters provide in-memory data storage for improved application performance. Disabling automatic minor version upgrades prevents the application of critical security patches and performance improvements. Outdated software increases the risk of successful attacks exploiting known vulnerabilities, leading to data breaches or service disruptions. The impact of this misconfiguration includes exposure to known vulnerabilities, potentially resulting in data loss, service outages, and compromised system integrity. Enabling automatic upgrades ensures timely patching, minimizing the window of vulnerability and improving the overall security posture. To mitigate this risk, enable the automatic minor version upgrade feature for all ElastiCache Redis clusters. Regularly review and update cluster configurations to ensure they remain aligned with security best practices and receive the latest security patches.

## Remediation

Manual steps: Amazon ElastiCache Cluster - Manual remediation steps: Sign into the AWS console. Navigate to the ElastiCache Dashboard Click on 'Redis caches' under the 'Resources' section Select the reported Redis cluster Click on the 'Modify' button In the 'Modify' page, under the 'Maintenance' section Find the 'Auto upgrade minor versions' setting and click on 'Enable' Click on 'Preview changes'. Under 'Apply immediately', select 'Yes' Click on 'Modify'.
