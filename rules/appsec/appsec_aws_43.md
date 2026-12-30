# AWS Kinesis streams are not encrypted using Server Side Encryption misconfiguration detected in code

ID: appsec/appsec_aws_43
Severity: Low
Tags: cortex-cloud, appsec

Amazon Kinesis Data Firehose is a streaming data pipeline service that can route messages to destinations such as S3, Redshift Elasticsearch and others. It can also be used to transform data properties before streaming to a defined destination. Kinesis provides server-side data encryption to protect sensitive information contained in the data stream. We recommend you ensure that your Kinesis streams are encrypted using server-side encryption (SSE).

## Response

Resource: AWS::Kinesis::Stream Arguments: Properties.StreamEncryption.EncryptionType Resources: KMSEncryption: Type: AWS::Kinesis::Stream Properties: ... StreamEncryption: ... EncryptionType: KMS
