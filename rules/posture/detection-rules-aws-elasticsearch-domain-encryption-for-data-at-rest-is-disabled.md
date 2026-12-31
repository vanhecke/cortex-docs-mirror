# AWS Elasticsearch domain Encryption for data at rest is disabled
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AMAZON_ELASTICSEARCH_DOMAIN
Clouds: AWS
FID: 60000129
FType: AWS Elasticsearch domain Encryption for data at rest is disabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-elasticsearch-domain-encryption-for-data-at-rest-is-disabled

## Description

Elasticsearch domains lacking encryption at rest are vulnerable to unauthorized data access. AWS Elasticsearch domains store sensitive data; disabling encryption at rest exposes this data to attackers who gain unauthorized access to the underlying storage. Compromise could result from a server breach or insider threat, leading to data exfiltration or modification. Attackers could read sensitive information in plain text from file systems, indices, logs, swap files, and snapshots. Data breaches from this misconfiguration can result in significant financial losses, regulatory penalties, and reputational damage. Encrypting data at rest ensures that even if an attacker gains access to the storage, the data remains unreadable without the decryption key, mitigating the impact of a breach. This is a critical security best practice for protecting sensitive data. Enable encryption at rest for all Elasticsearch domains. Use AWS KMS to manage encryption keys. Regularly audit the encryption status of all Elasticsearch domains to ensure ongoing compliance.

## Remediation

Enabling the encryption feature on existing domains requires Elasticsearch 6.7 or later. If your Elasticsearch is 6.7 or later, follow the below steps to enable encryption on the existing Elasticsearch domain: Sign in to the AWS console In the console, select the specific region fromthe region drop-down on the top right corner, for which the alert is generated Navigate to the Amazon OpenSearch Service Dashboard Go to ‘Domains’ under Managed cluster from the left panel, and choose the reported domain Click on the 'Actions' button, from the drop-down select 'Edit security configuration' In the Modify encryptions page, select the 'Enable encryption of data at rest' checkbox under the 'Encryption' section and choose KMS key as per your requirement. It is recommended to choose KMS CMKs instead of the default KMS [Default(aws/es)], to get more granular control on your Elasticsearch domain data. Click on 'Save changes'. If your Elasticsearch is less than version 6.7, then AWS Elasticsearch Domain encryption can be set only at the time of the creation of the domain. To resolve this alert, create a new domain with encryption using KMS Keys and then migrate all required Elasticsearch domain data from the reported Elasticsearch domain to this newly created domain. To set up the new Elasticsearch domain with encryption using KMS Key, refer to the following URL: https://docs.aws.amazon.com/elasticsearch-service/latest/developerguide/es-createupdatedomains.html To delete the reported ES domain, refer to the following URL: https://docs.aws.amazon.com/elasticsearch-service/latest/developerguide/es-gsg-deleting.html
