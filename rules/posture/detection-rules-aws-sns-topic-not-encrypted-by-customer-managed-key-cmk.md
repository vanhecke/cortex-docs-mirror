# AWS SNS Topic not encrypted by Customer Managed Key (CMK)
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: SNS_TOPIC_ATTRIBUTES
Clouds: AWS
FID: 60000868
FType: AWS SNS Topic not encrypted by Customer Managed Key (CMK)
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-sns-topic-not-encrypted-by-customer-managed-key-cmk

## Description

AWS Simple Notification Service (SNS) topics that are not encrypted with customer-managed keys expose sensitive data to unauthorized access. SNS topics, used for notifications, may contain confidential information. Default AWS-managed keys offer less control than customer-managed keys (CMKs). The service utilizes AWS-managed encryption keys by default for SNS topics. However, using CMKs provides enhanced security by granting the user complete control over encryption key management. Failure to utilize CMKs leaves sensitive data potentially accessible to unauthorized actors with AWS account access or through compromised AWS credentials. A misconfiguration resulting in unencrypted SNS topics exposes sensitive data transmitted via these topics, leading to data breaches and potential regulatory non-compliance. Using CMKs ensures that only authorized entities with access to the CMK can decrypt the messages. This strengthens data protection and reduces the risk of data exposure. Mitigate this risk by configuring all SNS topics to use CMKs for encryption. Regularly audit SNS topic configurations to ensure all topics are encrypted using CMKs. Remediate any unencrypted topics by applying the appropriate CMK immediately.

## Remediation

Manual steps: SNS Topic Attributes - Manual remediation steps: Log in to the AWS console In the console, select the specific region from the region drop-down on the top right corner, for which the alert is generated Go to the Amazon SNS Dashboard Click on 'Topics' Click on the reported Topic Click on 'Edit' button from the console top menu to access the topic configuration settings. Select the 'Encryption - optional', Ensure that Enable encryption option is selected. Select the 'AWS KMS key' from the box other than default '(Default) alias/aws/sns' key based on your business requirement. Choose 'Save changes' to apply the configuration changes.
