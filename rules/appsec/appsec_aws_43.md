# AWS Kinesis streams are not encrypted using Server Side Encryption misconfiguration detected in code
RuleID: APPSEC_AWS_43
Sev: LOW
Cat: Storage
Subcat: Encryption
FW: CloudFormation, Serverless, Terraform, Terraform Plan
Prov: AWS
MappedRule: 6ceaee38-344c-4249-8cff-eb62a8ee94ed
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-aws-43

## Impact

Amazon Kinesis Data Firehose is a streaming data pipeline service that can route messages to destinations such as S3, Redshift Elasticsearch and others. It can also be used to transform data properties before streaming to a defined destination. Kinesis provides server-side data encryption to protect sensitive information contained in the data stream. We recommend you ensure that your Kinesis streams are encrypted using server-side encryption (SSE).

## How to Fix

Resource: AWS::Kinesis::Stream Arguments: Properties.StreamEncryption.EncryptionType Resources: KMSEncryption: Type: AWS::Kinesis::Stream Properties: ... StreamEncryption: ... EncryptionType: KMS
