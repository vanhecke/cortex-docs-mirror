# AWS ElastiCache Redis cluster with encryption for data at rest disabled misconfiguration detected in

ID: appsec/appsec_aws_29
Severity: Low
Tags: cortex-cloud, appsec

ElastiCache for Redis offers default encryption at rest as a service, as well as the ability to use your own symmetric customer-managed customer master keys in AWS Key Management Service (KMS). ElastiCache for Redis at-rest encryption encrypts the following aspects: Disk during sync, backup and swap operations Backups stored in Amazon S3

## Response

Resource: AWS::ElastiCache::ReplicationGroup Arguments: AtRestEncryptionEnabled Resources: ReplicationGroup: Type: 'AWS::ElastiCache::ReplicationGroup' Properties: ... + AtRestEncryptionEnabled: True
