# AWS SQS queue encryption using default KMS key instead of CMK
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: SQS_QUEUE_ATTRIBUTES
Clouds: AWS
FID: 60000246
FType: AWS SQS queue encryption using default KMS key instead of CMK
GenFinding: yes
Tactic: TA0009 (TA0009)
Tech: T1530 (T1530)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-sqs-queue-encryption-using-default-kms-key-instead-of-cmk

## Description

AWS SQS queues encrypted with the default KMS key instead of a customer-managed key (CMK) pose a significant security risk. Using the default KMS key means the AWS service has access to your encryption keys, reducing your control over sensitive data. Amazon SQS offers server-side encryption using AWS-managed keys or customer-managed keys. The default KMS key provides less control than a CMK. An attacker gaining access to the default KMS key could decrypt all messages encrypted with it, leading to data breaches and potential compliance violations. Data breaches resulting from this misconfiguration can expose sensitive information, leading to financial loss, reputational damage, and legal penalties. Using CMKs ensures that only authorized users with appropriate permissions, specifically 'kms:Decrypt', have access to decryption keys, providing stronger control over sensitive data within SQS queues. To mitigate this, encrypt all SQS queues using a dedicated CMK. Regularly rotate the CMK keys to further strengthen security. Implement robust access controls to limit who can access and manage these keys.

## Remediation

Manual steps: SQS Queue Attributes - Manual remediation steps: Sign in to the AWS console Select the region, from the region drop-down, in which the alert is generated Navigate to Simple Queue Service (SQS) dashboard Choose the reported Simple Queue Service (SQS) Click on 'Queue Actions' and Choose 'Configure Queue' from the dropdown On 'Configure' popup, Under 'Server-Side Encryption (SSE) Settings' section; Choose an 'AWS KMS Customer Master Key (CMK)' from the drop-down list or copy existing key ARN instead of (Default) alias/aws/sqs key. Click on 'Save Changes'
