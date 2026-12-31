# AWS Elasticsearch domain publicly accessible
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AMAZON_ELASTICSEARCH_DOMAIN
Clouds: AWS
FID: 60000161
FType: AWS Elasticsearch domain publicly accessible
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1190 (T1190)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-elasticsearch-domain-publicly-accessible

## Description

Publicly accessible Amazon Elasticsearch domains pose a significant security risk, allowing unauthorized access to sensitive data. Elasticsearch domains should reside within a Virtual Private Cloud (VPC) for enhanced security and control. Elasticsearch services rely on network configurations to determine access. A public endpoint exposes the domain to the internet, bypassing security controls and potentially leading to data breaches or unauthorized modifications. Untrusted IPs can directly access the domain, compromising sensitive information. The impact of this misconfiguration includes data exfiltration, unauthorized data modification, and potential service disruption. Restricting access to only trusted networks via VPC integration is crucial for data protection and maintaining operational integrity. To mitigate this risk, ensure all Elasticsearch domains are deployed within a VPC. Configure appropriate security groups to restrict inbound and outbound traffic, allowing only necessary access from trusted IP addresses and resources. Regularly review and update security group rules to maintain a strong security posture.

## Remediation

Manual steps: Amazon Elasticsearch Domain - Manual remediation steps: VPC for AWS Elasticsearch domain can be set only at the time of the creation of domain. So to resolve this alert, create a new domain with VPC, then migrate all required Elasticsearch domain data from the reported Elasticsearch domain to this newly created domain and delete reported Elasticsearch domain. To set up the new ES domain with VPC, refer the following URL: https://docs.aws.amazon.com/elasticsearch-service/latest/developerguide/es-createupdatedomains.html To create Elasticsearch domain within VPC, In Network configuration choose VPC access instead of Public access. To delete reported ES domain, refer the following URL: https://docs.aws.amazon.com/elasticsearch-service/latest/developerguide/es-gsg-deleting.html
