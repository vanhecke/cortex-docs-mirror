# Unencrypted ECR repositories misconfiguration detected in code

ID: appsec/appsec_aws_136
Severity: Low
Tags: cortex-cloud, appsec

Encrypting your ECR repositories helps protect your data from unauthorized access or tampering. That way, you can ensure that only authorized users can access and modify the contents of your repositories. Such action can help protect against external threats such as hackers or malware, as well as internal threats such as accidental or unauthorized access.

## Response

Resource: AWS::ECR::Repository Arguments: Properties.EncryptionConfiguration.EncryptionType Resources: KMSEncryption: Type: AWS::ECR::Repository Properties: ... + EncryptionConfiguration: + EncryptionType: "KMS" ...
