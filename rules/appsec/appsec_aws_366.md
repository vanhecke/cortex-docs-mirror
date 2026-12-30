# AWS Cognito identity pool allows unauthenticated guest access misconfiguration detected in code

ID: appsec/appsec_aws_366
Severity: Medium
Tags: cortex-cloud, appsec

This rule checks whether AWS Cognito identity pools allows unauthenticated guest access. Guest access poses a security risk as it could enable unauthorized individuals to access sensitive data or functionality. Disabling guest access helps maintain system and data security.

## Response

CloudFormation Resource: AWS::Cognito::IdentityPool Arguments: Properties/AllowUnauthenticatedIdentities To fix this issue: Set the AllowUnauthenticatedIdentities property within the AWS::Cognito::IdentityPool resource to false in your CloudFormation template, as displayed in the example below. Resources: Pass: Type: AWS::Cognito::IdentityPool Properties: ... AllowUnauthenticatedIdentities: False
