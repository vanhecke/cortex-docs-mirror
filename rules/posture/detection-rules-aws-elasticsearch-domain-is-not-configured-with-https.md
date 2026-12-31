# AWS Elasticsearch domain is not configured with HTTPS
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AMAZON_ELASTICSEARCH_DOMAIN
Clouds: AWS
FID: 60000567
FType: AWS Elasticsearch domain is not configured with HTTPS
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1600 (T1600)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-elasticsearch-domain-is-not-configured-with-https

## Description

Elasticsearch domains lacking HTTPS encryption expose sensitive data to interception and unauthorized access. This misconfiguration allows attackers to eavesdrop on communication between applications and the Elasticsearch domain, potentially exposing sensitive data. The Elasticsearch service allows configuring HTTPS for all communication. Disabling HTTPS removes the encryption layer protecting data in transit. Consequently, attackers can easily intercept network traffic, potentially leading to data breaches, unauthorized access, and compliance violations. Man-in-the-middle attacks become significantly more likely. A successful attack could result in data exfiltration, unauthorized modifications, or complete service disruption. Maintaining HTTPS encryption is crucial for data confidentiality and integrity, ensuring compliance with industry regulations and preventing significant security breaches. The lack of encryption significantly increases the risk of data compromise. To mitigate this misconfiguration, ensure all Elasticsearch domains are configured to enforce HTTPS. Enable HTTPS at the domain level, and verify that all applications and clients connect using HTTPS. Regularly audit the configuration to ensure persistent compliance. Restrict access to the Elasticsearch domain through network security groups to further enhance security.

## Remediation

Manual steps: Amazon Elasticsearch Domain - Manual remediation steps: Log in to the AWS Console In the console, select the specific region from the region drop-down on the top right corner, for which the alert is generated. Navigate to Amazon OpenSearch Service Dashboard Go to 'Domains' under Managed cluster from the left panel Choose the reported domain Click on 'Actions', from drop-down choose 'Edit security configuration' In 'Edit security configuration' page, Enable 'Require HTTPS for all traffic to the domain' in the Encryption section Click on 'Save changes'
