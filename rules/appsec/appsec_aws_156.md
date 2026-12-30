# Workspace root volumes are not encrypted misconfiguration detected in code

ID: appsec/appsec_aws_156
Severity: Medium
Tags: cortex-cloud, appsec

Encrypting your Workspace root volumes helps protect your data from unauthorized access or tampering. That way, you can ensure that only authorized users can access and modify the contents of your volumes. Such action can help protect against external threats such as hackers or malware, as well as internal threats such as accidental or unauthorized access.

## Response

Resource: AWS::WorkSpaces::Workspace Arguments: Properties.RootVolumeEncryptionEnabled Type: AWS::WorkSpaces::Workspace ... Properties: ... + RootVolumeEncryptionEnabled: true
