# AWS Customer Master Key (CMK) rotation is not enabled misconfiguration detected in code

ID: appsec/appsec_aws_7
Severity: Low
Tags: cortex-cloud, appsec

This policy identifies Customer Master Keys (CMKs) that are not enabled with key rotation. AWS KMS (Key Management Service) allows customers to create master keys to encrypt sensitive data in different services. As a security best practice, it is important to rotate the keys periodically so that if the keys are compromised, the data in the underlying service is still secure with the new keys.

## Response

Resource: AWS::KMS::Key Attribute: EnableKeyRotation - (Optional) Specifies whether key rotation is enabled. Defaults to false. Type: AWS::KMS::Key Properties: ... + EnableKeyRotation: true0
