# AWS SQS Queue not configured with server side encryption
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: SQS_QUEUE_ATTRIBUTES
Clouds: AWS
FID: 60000658
FType: AWS SQS Queue not configured with server side encryption
GenFinding: yes
Tactic: TA0040 (TA0040)
Tech: T1486 (T1486)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-sqs-queue-not-configured-with-server-side-encryption

## Description

Unencrypted Amazon SQS queues expose sensitive data stored within them to unauthorized access and potential breaches. Amazon SQS offers server-side encryption (SSE) for data at rest, protecting messages with encryption keys managed by AWS. Disabling SSE leaves messages vulnerable to theft or unauthorized access if the queue is compromised. Attackers could exploit this misconfiguration to gain sensitive information. Data breaches resulting from this misconfiguration could lead to significant financial losses, reputational damage, and regulatory penalties. Implementing SSE ensures data confidentiality, even if the underlying storage is compromised, aligning with best practices for data protection. Enable server-side encryption (SSE) for all SQS queues. Regularly audit queue configurations to ensure SSE remains enabled. Consider using encryption keys managed by AWS KMS for enhanced control and auditing capabilities.

## Remediation

Manual steps: SQS Queue Attributes - Manual remediation steps: To configure server-side encryption for AWS SQS queue follow below URL as required: To configure Amazon SQS key (SSE-SQS) for a queue: https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-configure-sqs-sse-queue.html To configure AWS Key Management Service key (SSE-KMS) for a queue: https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-configure-sse-existing-queue.html
