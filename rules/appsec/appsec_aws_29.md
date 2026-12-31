# AWS ElastiCache Redis cluster with encryption for data at rest disabled misconfiguration detected in
RuleID: APPSEC_AWS_29
Sev: LOW
Cat: Storage
Subcat: Encryption
FW: CloudFormation, Serverless, Terraform, Terraform Plan
Prov: AWS
MappedRule: f22216ac-8065-43fc-81d4-18ea427af666
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-aws-29

## Impact

ElastiCache for Redis offers default encryption at rest as a service, as well as the ability to use your own symmetric customer-managed customer master keys in AWS Key Management Service (KMS). ElastiCache for Redis at-rest encryption encrypts the following aspects: Disk during sync, backup and swap operations Backups stored in Amazon S3

## How to Fix

Resource: AWS::ElastiCache::ReplicationGroup Arguments: AtRestEncryptionEnabled Resources: ReplicationGroup: Type: 'AWS::ElastiCache::ReplicationGroup' Properties: ... + AtRestEncryptionEnabled: True
