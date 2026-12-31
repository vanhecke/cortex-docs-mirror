# AWS Kinesis streams encryption using default KMS keys instead of Customer's Managed Master Keys
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: KINESIS_STREAM
Clouds: AWS
FID: 60000130
FType: AWS Kinesis streams encryption using default KMS keys instead of Customer's Managed Master Keys
GenFinding: yes
Tactic: TA0009 (TA0009)
Tech: T1530 (T1530)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-kinesis-streams-encryption-using-default-kms-keys-instead-of-customer-s-managed-master-keys

## Description

AWS Kinesis streams encrypted with default KMS keys instead of customer-managed keys represent a significant security misconfiguration. Using default keys means the customer lacks control over the encryption keys, increasing the risk of data breaches if AWS's keys are compromised. Kinesis streams process and store streaming data. Default KMS keys are managed by AWS, and their compromise could expose sensitive data stored within the streams. Attackers exploiting this misconfiguration could gain unauthorized access to sensitive information. The impact of this misconfiguration is data exposure and loss of control over sensitive data. Using customer-managed keys ensures that only authorized personnel with appropriate access can manage and control the encryption keys. This adherence to the principle of least privilege greatly reduces the attack surface. To remediate this, enforce the use of customer-managed KMS keys for all Kinesis streams. Regularly audit Kinesis stream configurations to ensure compliance and promptly address any identified instances of default key usage. Implement strong access controls for these customer-managed keys.

## Remediation

Manual steps: Kinesis Stream - Manual remediation steps: Sign in to the AWS Console Go to Kinesis Service Select the reported Kinesis data stream for the corresponding region Under Server-side encryption, Click on Edit Choose Enabled Under KMS master key, You can choose any KMS other than the default (Default) aws/kinesis Click Save
