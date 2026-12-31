# Not all data stored in Aurora is securely encrypted at rest misconfiguration detected in code
RuleID: APPSEC_AWS_96
Sev: HIGH
Cat: Storage
Subcat: Encryption
FW: CloudFormation, Serverless, Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-aws-96

## Impact

This rule examines the resource aws_rds_cluster to check that encryption is set up. The property storage_encrypted is examined.

## How to Fix

Resource: AWS::RDS::DBCluster Arguments: Properties.StorageEncrypted Resources: Aurora: Type: 'AWS::RDS::DBCluster' Properties: ... Engine: 'aurora' + StorageEncrypted: true ...
