# AWS Lambda function URL AuthType set to NONE misconfiguration detected in code

ID: appsec/appsec_aws_258
Severity: Medium
Tags: cortex-cloud, appsec

This rule identifies AWS Lambda functions which have function URL AuthType set to NONE. AuthType determines how Lambda authenticates or authorises requests to your function URL. When AuthType is set to NONE, Lambda doesn't perform any authentication before invoking your function. It is highly recommended to set AuthType to AWS_IAM for Lambda function URL to authenticate via AWS IAM.

## Response

To fix this issue, ensure that the AuthType property in the AWS::Lambda::Url resource is set to a value other than None. For example, you can set it to AWS_IAM to enforce IAM-based authentication. Example: { "Resources": { "MyLambdaFunctionURL": { "Type": "AWS::Lambda::Url", "Properties": { - "AuthType": None, + "AuthType": "AWS_IAM", ... } } } } --- Resources: MyLambdaFunctionURL: Type: AWS::Lambda::Url Properties: - AuthType: None + AuthType: AWS_IAM ...
