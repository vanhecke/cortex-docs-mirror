# AWS Redshift instances are not encrypted misconfiguration detected in code
RuleID: APPSEC_AWS_64
Sev: LOW
Cat: Storage
Subcat: Encryption
FW: CloudFormation, Serverless, Terraform, Terraform Plan
Prov: AWS
MappedRule: 0132bbb2-c733-4c36-9c5d-c58967c7d1a6
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-aws-64

## Impact

This rule identifies AWS Redshift instances which are not encrypted. These instances should be encrypted for clusters to help protect data at rest which otherwise can result in a data breach.

## How to Fix

Resource: AWS::Redshift::Cluster Arguments: Properties.Encrypted In order to mitigate this issue, ensure that Encrypted is set to true. Type: "AWS::Redshift::Cluster" Properties: ... + Encrypted: true
