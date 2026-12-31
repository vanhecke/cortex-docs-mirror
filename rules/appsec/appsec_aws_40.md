# AWS IAM policy attached to users misconfiguration detected in code
RuleID: APPSEC_AWS_40
Sev: LOW
Cat: IAM
Subcat: Overly Permissive
FW: CloudFormation, Serverless, Terraform, Terraform Plan
Prov: AWS
MappedRule: 2b7e07ba-56c8-42db-8db4-a4b65f5066c4
Tags: cortex-cloud; appsec
src: iac-security/iam/appsec-aws-40

## Impact

This rule identifies IAM policies attached to user. By default, IAM users, groups, and roles have no access to AWS resources. IAM policies are the means by which privileges are granted to users, groups, or roles. It is recommended that IAM policies be applied directly to groups but not users.

## How to Fix

Resource: AWS::IAM::Policy Arguments: Properties.Users { "Resources: ExamplePolicy: Type: 'AWS::IAM::Policy' Properties: ... - Users: - - example_user", }
