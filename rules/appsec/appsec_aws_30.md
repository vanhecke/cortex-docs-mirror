# AWS ElastiCache Redis cluster with in-transit encryption disabled (Replication group) misconfigurati

ID: appsec/appsec_aws_30
Severity: Low
Tags: cortex-cloud, appsec

ElastiCache for Redis offers optional encryption in transit. In-transit encryption provides an additional layer of data protection when transferring data over standard HTTPS protocol. In-transit encryption can only be enabled on Redis replication groups at time of their creation. ElastiCache for Redis in-transit encryption enables the following features: Encrypted connections: server and client connections are Secure Socket Layer (SSL) encrypted. Encrypted replication: data transfer between primary replicas is encrypted. Server authentication. Client authentication. //

## Response

Resources: ReplicationGroup: Type: 'AWS::ElastiCache::ReplicationGroup' Properties: ... + TransitEncryptionEnabled: True
