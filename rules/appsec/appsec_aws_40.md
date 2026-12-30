# AWS IAM policy attached to users misconfiguration detected in code

ID: appsec/appsec_aws_40
Severity: Low
Tags: cortex-cloud, appsec

This rule identifies IAM policies attached to user. By default, IAM users, groups, and roles have no access to AWS resources. IAM policies are the means by which privileges are granted to users, groups, or roles. It is recommended that IAM policies be applied directly to groups but not users.

## Response

Resource: AWS::IAM::Policy Arguments: Properties.Users { "Resources: ExamplePolicy: Type: 'AWS::IAM::Policy' Properties: ... - Users: - - example_user", }
