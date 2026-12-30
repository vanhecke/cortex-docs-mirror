# AWS KMS Key policy overly permissive misconfiguration detected in code

ID: appsec/appsec_aws_33
Severity: Medium
Tags: cortex-cloud, appsec

This rule identifies KMS Keys that have a key policy overly permissive. Key policies are the primary way to control access to customer master keys (CMKs) in AWS KMS. It is recommended to follow the principle of least privilege ensuring that KMS key policy does not have all the permissions to be able to complete a malicious action. For more details: https://docs.aws.amazon.com/kms/latest/developerguide/control-access-overview.html#overview-policy-elements

## Response

To fix this issue, ensure that the KMS key policy does not use wildcard (*) principals. Instead, specify specific AWS accounts or roles. Type: AWS::KMS::Key Properties: ... Statement: - ... Principal: - "*" - AWS: "*" + AWS: !Sub 'arn:aws:iam::${AWS::AccountId}:root'
