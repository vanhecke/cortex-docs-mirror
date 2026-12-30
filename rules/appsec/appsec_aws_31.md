# AWS ElastiCache Redis cluster with Redis AUTH feature disabled misconfiguration detected in code

ID: appsec/appsec_aws_31
Severity: Low
Tags: cortex-cloud, appsec

In Amazon ElastiCache, the Redis authentication command asks users to enter a password prior to being granted permission to execute Redis commands on a password-protected server. Authentication can only be enabled when you are creating clusters with the in-transit encryption option enabled. When Redis authentication is enabled, users are required to pass through an additional layer of authentication before gaining access to the server and gaining permission to perform actions. We recommend that all data stored in the ElastiCache Replication Group is securely encrypted in-transit with an authentication token.

## Response

Resources: ReplicationGroup: Type: 'AWS::ElastiCache::ReplicationGroup' Properties: ... + AuthToken: 'MySecret!AuthToken$' + TransitEncryptionEnabled: True
