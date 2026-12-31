# AWS OpenSearch Fine-grained access control is disabled
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AMAZON_ELASTICSEARCH_DOMAIN
Clouds: AWS
FID: 60000630
FType: AWS OpenSearch Fine-grained access control is disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-opensearch-fine-grained-access-control-is-disabled

## Description

AWS OpenSearch Service domains lacking fine-grained access control are vulnerable to unauthorized data access. This misconfiguration exposes sensitive data stored within the domain to malicious actors or unintended users. The OpenSearch Service's fine-grained access control (FGAC) feature allows granular control over access to indices and documents. Disabling FGAC removes this crucial layer of security, leaving the entire domain accessible to anyone with access to the domain's endpoint. Attackers could exploit this to read, modify, or delete sensitive data, resulting in data breaches or service disruptions. A compromised OpenSearch domain with disabled FGAC can lead to significant data loss, regulatory fines, reputational damage, and financial losses. Implementing FGAC ensures only authorized users can access specific data within the domain, significantly reducing the risk of unauthorized access and data breaches. This is a critical security best practice to protect sensitive information. Enable fine-grained access control on all AWS OpenSearch Service domains. Configure FGAC policies to restrict access based on roles and permissions, limiting access to only necessary data for each user or group. Regularly review and update FGAC policies to reflect changing security requirements and user roles. Monitor access logs for suspicious activity to detect potential unauthorized access attempts. For more information, please follow the URL given below, https://docs.aws.amazon.com/opensearch-service/latest/developerguide/fgac.html

## Remediation

Manual steps: Amazon Elasticsearch Domain - Manual remediation steps: To enable fine-grained access control on an existing domain (console) Enabling the encryption feature on existing domains requires Elasticsearch 6.7 or later. If your Elasticsearch 6.7 or later, follow below steps to enable encryption on existing Elasticsearch domain: Sign into the AWS console In the console, select the specific region from region drop down on the top right corner, for which the alert is generated Navigate to Amazon OpenSearch Service Dashboard From the navigation panel, Click on 'Domains' Under the 'Managed clusters' Select the reported domain and choose 'Actions' and 'Edit security configuration'. Select Enable fine-grained access control under the 'Fine-grained access control' section. 6a. Choose how to create the master user: If you want to use IAM for user management, choose Set IAM ARN as master user and specify the ARN for an IAM role. If you want to use the internal user database, choose Create master user and specify a username and password. 6b. (Optional) Select Enable migration period for open/IP-based access policy. Choose Save changes.
