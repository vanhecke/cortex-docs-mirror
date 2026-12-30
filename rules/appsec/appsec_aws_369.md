# AWS Sagemaker data quality job not encrypting communications between instances used for monitoring j

ID: appsec/appsec_aws_369
Severity: Low
Tags: cortex-cloud, appsec

This rule checks whether all communications between instances used for monitoring jobs in Amazon SageMaker Data Quality Jobs are encrypted. Encryption is crucial to safeguard sensitive information during transmission. Unencrypted data can be easily intercepted by unauthorized individuals, potentially leading to data breaches or other security incidents.

## Response

Resources: DataQualityJobDefinitionPass: Type: "AWS::SageMaker::DataQualityJobDefinition" Properties: ... NetworkConfig: + EnableInterContainerTrafficEncryption: True
