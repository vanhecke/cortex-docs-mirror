# Not all data stored in Aurora is securely encrypted at rest misconfiguration detected in code

ID: appsec/appsec_aws_96
Severity: High
Tags: cortex-cloud, appsec

This rule examines the resource aws_rds_cluster to check that encryption is set up. The property storage_encrypted is examined.

## Response

Resource: AWS::RDS::DBCluster Arguments: Properties.StorageEncrypted Resources: Aurora: Type: 'AWS::RDS::DBCluster' Properties: ... Engine: 'aurora' + StorageEncrypted: true ...
