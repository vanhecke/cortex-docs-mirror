# AWS Elasticsearch domain has Index slow logs set to disabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AMAZON_ELASTICSEARCH_DOMAIN
Clouds: AWS
FID: 60000134
FType: AWS Elasticsearch domain has Index slow logs set to disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685.002 (T1685.002)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-elasticsearch-domain-has-index-slow-logs-set-to-disabled

## Description

AWS Elasticsearch domains with index slow logs disabled present a significant security risk. Disabling this feature prevents monitoring of slow indexing operations, hindering the detection of performance bottlenecks that attackers might exploit for data exfiltration or denial-of-service attacks. The Elasticsearch service's index slow logs setting, when disabled, eliminates valuable performance monitoring data within AWS CloudWatch Logs. Without this logging, identifying performance issues becomes significantly more difficult. Attackers could leverage slow indexing to obscure malicious activity or overload the system, leading to data breaches or service disruptions. The impact of this misconfiguration is the loss of crucial performance visibility, making it challenging to proactively identify and respond to security threats. Enabling index slow logs provides comprehensive insights into indexing performance, facilitating prompt detection of anomalies and potential attacks. This proactive monitoring significantly enhances the security posture of the Elasticsearch domain. To mitigate this risk, ensure that index slow logs are enabled for all AWS Elasticsearch domains. Regularly review CloudWatch Logs for slow indexing events.

## Remediation

Manual steps: Amazon Elasticsearch Domain - Manual remediation steps: Sign in to the AWS console In the console, select the specific region from the region drop-down on the top right corner, for which the alert is generated Navigate to the Amazon OpenSearch Service Dashboard Go to 'Domains' under Managed cluster from the left panel Choose the reported domain Select the 'Logs' tab Choose Index slow logs and click on Enable In the 'Setup Index slow logs' section, In the 'Select log group from CloudWatch logs' setting, create/use an existing CloudWatch Logs log group as per your requirement In 'Specify CloudWatch access policy', create new/select an existing policy as per your requirement Click on 'Enable' The Index slow logs setting 'Status' should change now to 'Enabled'.
