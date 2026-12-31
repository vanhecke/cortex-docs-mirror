# AWS ElastiCache Redis cluster with in-transit encryption disabled (Replication group) misconfigurati
RuleID: APPSEC_AWS_30
Sev: LOW
Cat: Public Exposure
Subcat: Encryption And Protocols
FW: CloudFormation, Serverless, Terraform, Terraform Plan
Prov: AWS
MappedRule: 8d5d0339-c7be-4913-a610-3c7195106f60
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-aws-30

## Impact

ElastiCache for Redis offers optional encryption in transit. In-transit encryption provides an additional layer of data protection when transferring data over standard HTTPS protocol. In-transit encryption can only be enabled on Redis replication groups at time of their creation. ElastiCache for Redis in-transit encryption enables the following features: Encrypted connections: server and client connections are Secure Socket Layer (SSL) encrypted. Encrypted replication: data transfer between primary replicas is encrypted. Server authentication. Client authentication. //

## How to Fix

Resources: ReplicationGroup: Type: 'AWS::ElastiCache::ReplicationGroup' Properties: ... + TransitEncryptionEnabled: True
