# AWS CloudTrail logs are not encrypted using Customer Master Keys (CMKs) misconfiguration detected in

ID: appsec/appsec_aws_35
Severity: Low
Tags: cortex-cloud, appsec

Checks to ensure that CloudTrail logs are encrypted. AWS CloudTrail is a service that enables governance, compliance, operational & risk auditing of the AWS account. It is a compliance and security best practice to encrypt the CloudTrail data since it may contain sensitive information.

## Response

To fix this issue, ensure that the KMSKeyId property in the AWS::CloudTrail::Trail resource is set to a valid KMS key ID or ARN. Resources: myTrail: Type: AWS::CloudTrail::Trail Properties: ... + KMSKeyId: alias/MyAliasName
