# AWS Kinesis Firehose with Direct PUT as source has SSE encryption disabled
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: KINESIS_FIREHOSE_DELIVERY_STREAM
Clouds: AWS
FID: 60000696
FType: AWS Kinesis Firehose with Direct PUT as source has SSE encryption disabled
GenFinding: yes
Tactic: TA0040 (TA0040)
Tech: T1486 (T1486)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-kinesis-firehose-with-direct-put-as-source-has-sse-encryption-disabled

## Description

Amazon Kinesis Firehose streams using Direct PUT as a source without server-side encryption (SSE) enabled pose a significant security risk. Data stored within these streams remains unencrypted, making it vulnerable to unauthorized access and breaches if the underlying storage is compromised. Kinesis Firehose's Direct PUT source allows data to be written directly to the stream. Disabling SSE for this source leaves data at rest unencrypted within the underlying Amazon S3 storage. An attacker gaining access to this storage, whether through misconfiguration or a compromised account, could readily exfiltrate sensitive information. The impact of this misconfiguration is the exposure of sensitive data stored within the Kinesis Firehose stream. Maintaining data confidentiality and integrity is paramount, especially when dealing with sensitive information. SSE provides robust protection against unauthorized access and data breaches, fulfilling compliance requirements and minimizing risk. To remediate this, ensure that Server-Side Encryption is enabled for all Kinesis Firehose delivery streams that use Direct PUT as a source. Choose either SSE-S3 (using AWS managed keys) or SSE-KMS (using customer managed keys) based on your organization's key management strategy. Regularly audit Kinesis Firehose configurations to ensure SSE remains enabled and properly configured.

## Remediation

Manual steps: Kinesis Firehose Delivery Stream - Manual remediation steps: Sign in to the AWS Console Go to Amazon Kinesis Service Click on 'Delivery streams' Select the reported Kinesis Firehose for the corresponding region Click on 'Configuration' tab Under Server-side encryption, Click on Edit Choose 'Enable server-side encryption for source records in delivery stream' Under 'Encryption type' select 'Use AWS owned CMK' Click 'Save changes'
