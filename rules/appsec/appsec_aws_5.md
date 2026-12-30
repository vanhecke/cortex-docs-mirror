# AWS Elasticsearch domain Encryption for data at rest is disabled misconfiguration detected in code

ID: appsec/appsec_aws_5
Severity: Low
Tags: cortex-cloud, appsec

This rule identifies Elasticsearch domains for which encryption is disabled. Encryption of data at rest is required to prevent unauthorized users from accessing the sensitive information available on your Elasticsearch domains components. This may include all data of file systems, primary and replica indices, log files, memory swap files and automated snapshots. The Elasticsearch uses AWS KMS service to store and manage the encryption keys. It is highly recommended to implement encryption at rest when you are working with production data that have sensitive information, to protect from unauthorized access.

## Response

Resource: AWS::Elasticsearch::Domain Argument: Properties.EncryptionAtRestOptions.Enabled To mitigate this issue, ensure that the EncryptAtRestOptions property in the AWS::Elasticsearch::Domain resource is properly configured to enable encryption at rest. Example: { "Resources": { "ExampleElasticsearchDomain": { "Type": "AWS::Elasticsearch::Domain", "Properties": { "DomainName": "example", "EncryptAtRestOptions": { "Enabled": true } ... } } } } --- Resources: ExampleElasticsearchDomain: Type: AWS::Elasticsearch::Domain Properties: DomainName: example EncryptAtRestOptions: Enabled: true ...
