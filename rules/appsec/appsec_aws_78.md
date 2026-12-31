# CodeBuild project encryption is disabled misconfiguration detected in code
RuleID: APPSEC_AWS_78
Sev: MEDIUM
Cat: Storage
Subcat: Encryption
FW: CloudFormation, Serverless, Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-aws-78

## Impact

AWS CodeBuild is a fully managed build service in the cloud, that compiles source code, runs unit tests, and produces artifacts that are ready to deploy. We recommend enabling CodeBuild project encryption to protect sensitive information such as passwords and other credentials required to access external services during the build process, from security breaches. Build artifacts, such as a cache, logs, exported raw test report data files, and build results are encrypted by default using CMKs for Amazon S3 that are managed by the AWS Key Management Service. If you do not want to use these CMKs, you must create and configure a customer-managed CMK.

## How to Fix

Resources: CodeBuildProject: Type: AWS::CodeBuild::Project Properties: ... Artifacts: ... Type: S3 - EncryptionDisabled: True + EncryptionDisabled: False
