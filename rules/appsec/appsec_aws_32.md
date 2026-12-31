# AWS Private ECR repository policy is overly permissive misconfiguration detected in code
RuleID: APPSEC_AWS_32
Sev: MEDIUM
Cat: IAM
Subcat: Permissions
FW: CloudFormation, Serverless, Terraform, Terraform Plan
Prov: AWS
MappedRule: 8ce95833-8811-4ab6-b475-d8c9a59dbca6
Tags: cortex-cloud; appsec
src: iac-security/iam/appsec-aws-32

## Impact

This rule identifies AWS Private ECR repositories that have overly permissive registry policies. An ECR(Elastic Container Registry) repository is a collection of Docker images available on the AWS cloud. These images might contain sensitive information which should be restricted to unauthorized users.

## How to Fix

Resource: AWS::ECR::Repository Argument: Properties.RepositoryPolicyText.Statement.Principal Resources: MyRepository: Type: AWS::ECR::Repository Properties: ... RepositoryPolicyText: ... Statement: - ... - Principal: "*" + Principal: + AWS: + - "arn:aws:iam::123456789012:user/Bob" + - ...
