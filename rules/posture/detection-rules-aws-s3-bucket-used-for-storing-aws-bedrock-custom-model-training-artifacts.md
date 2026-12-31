# AWS S3 bucket used for storing AWS Bedrock Custom model training artifacts
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: S3_BUCKET
Clouds: AWS
FID: 60001436
FType: AWS S3 bucket used for storing AWS Bedrock Custom model training artifacts
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-s3-bucket-used-for-storing-aws-bedrock-custom-model-training-artifacts

## Description

AWS S3 buckets storing AWS Bedrock custom model training artifacts could lead to data breaches and unauthorized access to sensitive model information in case of compromise. AWS Bedrock uses S3 buckets to store training job outputs, including model artifacts. A misconfiguration, such as public access or overly permissive ‘GetObject’ permissions, exposes these artifacts to unauthorized access, potentially leading to intellectual property theft, model manipulation, or unauthorized model usage. Untrusted IPs accessing these buckets pose a significant risk. Data breaches resulting from this misconfiguration could expose valuable intellectual property and sensitive business data, causing reputational damage and financial losses. Strict access control is crucial to prevent unauthorized access and maintain the confidentiality and integrity of the model training data. Implement strong access controls, including limiting access to only authorized users and IP addresses. Enable server-side encryption (SSE) to protect data at rest. Regularly review and audit bucket permissions and access logs to detect and address potential misconfigurations promptly. Employ least privilege access control and consider using IAM roles instead of access keys. NOTE: This rule is designed to identify the S3 buckets utilized for storing results and storing artifacts generated from training custom models in AWS Bedrock. It does not signify any detected misconfiguration or security risk.

## Remediation

To protect the S3 buckets utilized by the AWS Bedrock Custom model training results data, please refer to the following link for recommended best practices https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html
