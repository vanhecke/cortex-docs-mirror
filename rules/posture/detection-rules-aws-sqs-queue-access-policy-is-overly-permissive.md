# AWS SQS queue access policy is overly permissive
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: SQS_QUEUE_ATTRIBUTES
Clouds: AWS
FID: 60000503
FType: AWS SQS queue access policy is overly permissive
GenFinding: yes
Tactic: TA0004 (TA0004)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-sqs-queue-access-policy-is-overly-permissive

## Description

Overly permissive AWS SQS queue access policies enable unauthorized access to sensitive data within the queue. This misconfiguration exposes the queue to data breaches and potential service disruptions. Amazon SQS queues rely on access policies to control who can send and receive messages. A poorly configured policy grants excessive permissions, such as 'SendMessage' and 'ReceiveMessage', to untrusted principals. Attackers could exploit this to inject malicious messages, exfiltrate sensitive data, or disrupt queue operations, leading to a range of security and business impacts. The impact of this misconfiguration includes data breaches, unauthorized message modification, denial-of-service attacks, and potential regulatory non-compliance. Least privilege access ensures only authorized entities can interact with the queue, minimizing the potential blast radius of a compromise and upholding security best practices. Implement least privilege access control on all SQS queues. Regularly review and update access policies, granting only the necessary permissions to specific users, roles, and accounts. Restrict access to trusted IP addresses, and monitor queue activity for any suspicious behavior. Employ robust logging and alerting to detect and respond to unauthorized access attempts promptly.

## Remediation

Manual steps: SQS Queue Attributes - Manual remediation steps: Log in to the AWS console Select the region, from the region drop-down, in which the alert is generated Navigate to Simple Queue Service (SQS) dashboard Choose the reported Simple Queue Service (SQS) and choose 'Edit' Scroll to the 'Access policy' section Edit the access policy statements in the input box, Make sure the 'Principal' is not set to '*', which makes your SQS queues accessible to any anonymous users. When you finish configuring the access policy, choose 'Save'.
