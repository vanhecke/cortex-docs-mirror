# AWS Sagemaker data quality job not encrypting communications between instances used for monitoring j
RuleID: APPSEC_AWS_369
Sev: LOW
Cat: Storage
Subcat: Encryption
FW: CloudFormation, Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/ai-and-machine-learning/appsec-aws-369

## Impact

This rule checks whether all communications between instances used for monitoring jobs in Amazon SageMaker Data Quality Jobs are encrypted. Encryption is crucial to safeguard sensitive information during transmission. Unencrypted data can be easily intercepted by unauthorized individuals, potentially leading to data breaches or other security incidents.

## How to Fix

Resources: DataQualityJobDefinitionPass: Type: "AWS::SageMaker::DataQualityJobDefinition" Properties: ... NetworkConfig: + EnableInterContainerTrafficEncryption: True
