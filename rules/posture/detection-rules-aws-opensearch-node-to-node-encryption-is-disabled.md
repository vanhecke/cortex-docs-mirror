# AWS OpenSearch node-to-node encryption is disabled
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AMAZON_ELASTICSEARCH_DOMAIN
Clouds: AWS
FID: 60000699
FType: AWS OpenSearch node-to-node encryption is disabled
GenFinding: yes
Tactic: TA0009 (TA0009)
Tech: T1530 (T1530)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-opensearch-node-to-node-encryption-is-disabled

## Description

AWS OpenSearch Service domains lacking node-to-node encryption are vulnerable to data breaches. This misconfiguration exposes inter-node communication to eavesdropping and manipulation within the VPC. OpenSearch domains, by default, use unencrypted communication between nodes within their VPC. Disabling node-to-node encryption removes a crucial security layer. Attackers might intercept sensitive data transmitted between nodes, leading to data exfiltration or unauthorized modification of the OpenSearch cluster. The impact of this misconfiguration is significant, potentially resulting in data breaches, unauthorized access to sensitive information, and disruption of service. Enabling node-to-node encryption ensures all communication between OpenSearch nodes is secured via TLS, protecting data in transit. To mitigate this risk, enable node-to-node encryption for all AWS OpenSearch Service domains. Regularly audit the encryption settings of all domains to ensure the security configuration remains effective. Prioritize implementing and verifying this security measure to safeguard sensitive data within your OpenSearch clusters.

## Remediation

Manual steps: Amazon Elasticsearch Domain - Manual remediation steps: Go to https://aws.amazon.com, and then choose Sign In to the Console Under Analytics, choose Amazon OpenSearch Service Choose your domain Choose Actions, Edit security configuration Under Encryption section, check Node-to-node encryption Click Save changes button For more details on node-to-node encryption for an Amazon OpenSearch Service Domain, follow below mentioned URL: https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ntn.html Note: Node-to-node encryption is supported only from OpenSearch 6.0 or later. To upgrade older versions of AWS OpenSearch please refer to the URL given below, https://docs.aws.amazon.com/opensearch-service/latest/developerguide/version-migration.html
