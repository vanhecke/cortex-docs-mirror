# AWS Kinesis streams are not encrypted using Server Side Encryption
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: KINESIS_STREAM
Clouds: AWS
FID: 60000127
FType: AWS Kinesis streams are not encrypted using Server Side Encryption
GenFinding: yes
Tactic: TA0040 (TA0040)
Tech: T1486 (T1486)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-kinesis-streams-are-not-encrypted-using-server-side-encryption

## Description

Unencrypted AWS Kinesis streams expose sensitive data stored within them to unauthorized access. Kinesis streams, used for real-time data processing, lack server-side encryption, leaving data vulnerable during storage. This misconfiguration allows attackers to potentially intercept and exfiltrate sensitive information if they gain access to the underlying storage. Kinesis streams are a critical component for many applications relying on real-time data pipelines. Without server-side encryption, data at rest is vulnerable to unauthorized access and breaches. Attackers exploiting this misconfiguration could compromise sensitive business information, personally identifiable information (PII), or other confidential data. Data breaches can lead to significant financial and reputational damage, regulatory fines, and loss of customer trust. The impact of this misconfiguration is the potential exposure of sensitive data stored in the Kinesis stream, leading to data breaches and associated financial and legal repercussions. Implementing server-side encryption is a fundamental security best practice to protect data at rest, minimizing the risk of unauthorized access and data breaches, thereby maintaining data confidentiality and compliance. To mitigate this risk, ensure all Kinesis streams utilize server-side encryption (SSE). Configure SSE-KMS to encrypt data with AWS-managed keys or customer-managed keys (CMKs) for enhanced control and security. Regularly audit your Kinesis streams to verify that encryption remains enabled and properly configured.

## Remediation

Manual steps: Kinesis Stream - Manual remediation steps: Sign in to the AWS Console Go to Kinesis Service Select the reported Kinesis data stream for the corresponding region Under Server-side encryption, Click on Edit Choose Enabled Under KMS master key, You can choose any KMS other than the default (Default) aws/kinesis Click Save
