# AWS Elasticsearch domain has Search slow logs set to disabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AMAZON_ELASTICSEARCH_DOMAIN
Clouds: AWS
FID: 60000133
FType: AWS Elasticsearch domain has Search slow logs set to disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685.002 (T1685.002)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-elasticsearch-domain-has-search-slow-logs-set-to-disabled

## Description

Disabling Search slow logs on AWS Elasticsearch domains exposes them to performance issues and potential security risks, hindering proactive identification and mitigation of slow search queries. AWS Elasticsearch domains rely on CloudWatch Logs for detailed performance monitoring. Disabling Search slow logs prevents logging of slow search queries, masking performance bottlenecks that attackers could exploit for denial-of-service attacks or data exfiltration. Lack of visibility into query performance makes timely remediation difficult, potentially leading to significant service disruption. The impact of this misconfiguration is a lack of real-time performance insights, potentially resulting in degraded service availability and compromised data security. Enabling Search slow logs provides crucial monitoring data, allowing for prompt detection and resolution of performance issues before they impact users or create security vulnerabilities. It enables proactive identification of slow or inefficient queries, enhancing the overall security posture. To mitigate this, ensure Search slow logs are enabled for all AWS Elasticsearch domains. Regularly review CloudWatch Logs for slow query patterns. Implement automated alerts based on slow query thresholds to promptly address performance degradation. Consider query optimization strategies to improve efficiency and reduce the occurrence of slow queries.

## Remediation

Manual steps: Amazon Elasticsearch Domain - Manual remediation steps: Sign into the AWS console In the console, select the specific region from region drop down on the top right corner, for which the alert is generated Navigate to Amazon OpenSearch Service Dashboard From the navigation panel, Click on 'Domains' Under the 'Managed clusters' Select the reported domain Select the 'Logs' tab In 'CloudWatch Logs' section, Choose 'Search slow logs' and click on 'Enable' In 'Set up Search slow logs' section, In 'Select log group from CloudWatch logs' setting, Create/Use existing CloudWatch Logs log group as per your requirement In 'Specify CloudWatch access policy' section, Create/Select the 'Resource access policy' as per your requirement Click 'Enable'
