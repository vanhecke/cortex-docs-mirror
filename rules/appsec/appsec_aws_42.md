# AWS Elastic File System (EFS) with encryption for data at rest is disabled misconfiguration detected
RuleID: APPSEC_AWS_42
Sev: LOW
Cat: Storage
Subcat: Encryption
FW: CloudFormation, Serverless, Terraform, Terraform Plan
Prov: AWS
MappedRule: 5eb50d57-7e94-4204-a4e7-3471b3f7e82e
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-aws-42

## Impact

Amazon Elastic File System (Amazon EFS) is a simple, scalable file storage solution for AWS services and on-premises resources. Amazon EFS is built to elastically scale on-demand. It grows and shrinks automatically as files are added and removed. It is essential to encrypt your Amazon EFS to protect data and metadata against unauthorized access. Encrypting your Amazon EFS also fulfils compliance requirements for data-at-rest encryption when file systems are used in production systems.

## How to Fix

Resource: AWS::EFS::FileSystem Arguments: Encrypted - (Optional) If true, the disk will be encrypted. If you are using AWS KMS you can optionally provides a KMS customer master key. Resources: FileSystemResource: Type: 'AWS::EFS::FileSystem' Properties: ... + Encrypted: true
