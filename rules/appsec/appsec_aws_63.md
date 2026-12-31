# AWS IAM policy documents allow * (asterisk) as a statement's action misconfiguration detected in cod
RuleID: APPSEC_AWS_63
Sev: HIGH
Cat: IAM
Subcat: Overly Permissive
FW: CloudFormation, Serverless, Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/iam/appsec-aws-63

## Impact

This rule ensures that IAM policy documents do not allow "" as a statement's actions. Allowing "" in the actions of an IAM policy grants permissions to all actions, which can lead to potential security risks and unauthorized access. This rule checks whether any IAM policy documents contain statements with "Action": "*", which should be avoided.

## How to Fix

To fix this issue, ensure that the IAM policy statements do not use "*" in the actions. Instead, specify the specific actions that are required. Example: Resources: MyIAMRole: Type: AWS::IAM::Role Properties: ... Policies: - PolicyName: "example-policy" PolicyDocument: Version: "2012-10-17" Statement: - Effect: "Allow" Action: - - "*" Resource: - "arn:aws:s3:::example-bucket" - "arn:aws:s3:::example-bucket/*"
