# DocumentDB is not encrypted at rest misconfiguration detected in code

ID: appsec/appsec_aws_74
Severity: Medium
Tags: cortex-cloud, appsec

This rule ensures that Amazon DocumentDB (DocDB) clusters are encrypted at rest. Encrypting data at rest protects the data stored in your DocDB clusters from unauthorized access and potential data breaches. By default, DocDB clusters are unencrypted, so it is crucial to enable encryption to secure your data.

## Response

To fix this issue, ensure that the StorageEncrypted property in the AWS::DocDB::DBCluster resource is set to true. Example: { "Resources": { "MyDocDBCluster": { "Type": "AWS::DocDB::DBCluster", "Properties": { + "StorageEncrypted": true, ... } } } } --- Resources: MyDocDBCluster: Type: AWS::DocDB::DBCluster Properties: + StorageEncrypted: true ...
