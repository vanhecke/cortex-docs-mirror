# DocumentDB is not encrypted at rest misconfiguration detected in code
RuleID: APPSEC_AWS_74
Sev: MEDIUM
Cat: Storage
Subcat: Encryption
FW: CloudFormation, Serverless, Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-aws-74

## Impact

This rule ensures that Amazon DocumentDB (DocDB) clusters are encrypted at rest. Encrypting data at rest protects the data stored in your DocDB clusters from unauthorized access and potential data breaches. By default, DocDB clusters are unencrypted, so it is crucial to enable encryption to secure your data.

## How to Fix

To fix this issue, ensure that the StorageEncrypted property in the AWS::DocDB::DBCluster resource is set to true. Example: { "Resources": { "MyDocDBCluster": { "Type": "AWS::DocDB::DBCluster", "Properties": { + "StorageEncrypted": true, ... } } } } --- Resources: MyDocDBCluster: Type: AWS::DocDB::DBCluster Properties: + StorageEncrypted: true ...
