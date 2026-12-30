# AWS Elastic File System (EFS) with encryption for data at rest is disabled misconfiguration detected

ID: appsec/appsec_aws_42
Severity: Low
Tags: cortex-cloud, appsec

Amazon Elastic File System (Amazon EFS) is a simple, scalable file storage solution for AWS services and on-premises resources. Amazon EFS is built to elastically scale on-demand. It grows and shrinks automatically as files are added and removed. It is essential to encrypt your Amazon EFS to protect data and metadata against unauthorized access. Encrypting your Amazon EFS also fulfils compliance requirements for data-at-rest encryption when file systems are used in production systems.

## Response

Resource: AWS::EFS::FileSystem Arguments: Encrypted - (Optional) If true, the disk will be encrypted. If you are using AWS KMS you can optionally provides a KMS customer master key. Resources: FileSystemResource: Type: 'AWS::EFS::FileSystem' Properties: ... + Encrypted: true
