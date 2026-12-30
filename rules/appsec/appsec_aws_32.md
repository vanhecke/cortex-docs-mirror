# AWS Private ECR repository policy is overly permissive misconfiguration detected in code

ID: appsec/appsec_aws_32
Severity: Medium
Tags: cortex-cloud, appsec

This rule identifies AWS Private ECR repositories that have overly permissive registry policies. An ECR(Elastic Container Registry) repository is a collection of Docker images available on the AWS cloud. These images might contain sensitive information which should be restricted to unauthorized users.

## Response

Resource: AWS::ECR::Repository Argument: Properties.RepositoryPolicyText.Statement.Principal Resources: MyRepository: Type: AWS::ECR::Repository Properties: ... RepositoryPolicyText: ... Statement: - ... - Principal: "*" + Principal: + AWS: + - "arn:aws:iam::123456789012:user/Bob" + - ...
