# AWS Elasticsearch domain has Dedicated master set to disabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AMAZON_ELASTICSEARCH_DOMAIN
Clouds: AWS
FID: 60000132
FType: AWS Elasticsearch domain has Dedicated master set to disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-elasticsearch-domain-has-dedicated-master-set-to-disabled

## Description

AWS Elasticsearch domains with dedicated master nodes disabled are susceptible to performance degradation and potential service disruptions. Disabling dedicated master nodes forces data nodes to handle both data management and cluster management tasks, leading to resource contention and reduced efficiency. Elasticsearch domains rely on dedicated master nodes for efficient cluster management. Without them, data nodes become overloaded, impacting search performance and increasing latency. This misconfiguration increases the risk of cluster instability, making the domain vulnerable to denial-of-service attacks and data loss. An attacker could exploit this performance bottleneck to disrupt services. The impact of this misconfiguration includes decreased application performance, increased latency, and potential service outages. Maintaining dedicated master nodes enhances resilience and scalability, ensuring optimal performance under heavy load and preventing service disruptions. This best practice ensures efficient cluster management and resource utilization. To remediate this, enable dedicated master nodes for all Elasticsearch domains. Regularly review and monitor the health and performance of your Elasticsearch clusters. Consider implementing automated alerts to proactively identify and address potential issues before they impact service availability.

## Remediation

Manual steps: Amazon Elasticsearch Domain - Manual remediation steps: Sign into the AWS console In the console, select the specific region from region drop down on the top right corner, for which the alert is generated Navigate to Amazon OpenSearch Service Dashboard Go to 'Domains' under Managed cluster from the left panel Choose reported Elasticsearch domain Click on 'Action' button and choose 'Edit cluster configuration' On the 'Edit cluster configuration' page, Check 'Enable dedicated master' checkbox to enable dedicated master nodes for the current cluster. Select the 'Instance type' based on your ES cluster requirements from the dropdown list. Note: As dedicated master nodes do not hold any data nor process any search and query requests, the instance node for this role typically does not require a large amount of CPU/RAM. Select the 'Number of master nodes' from dropdown list to allocate dedicated master nodes. Click on 'Save changes'
