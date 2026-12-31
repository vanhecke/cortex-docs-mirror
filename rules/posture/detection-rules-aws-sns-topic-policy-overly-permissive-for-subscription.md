# AWS SNS topic policy overly permissive for subscription
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: SNS_TOPIC_ATTRIBUTES
Clouds: AWS
FID: 60000544
FType: AWS SNS topic policy overly permissive for subscription
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-sns-topic-policy-overly-permissive-for-subscription

## Description

Overly permissive AWS Simple Notification Service (SNS) topic policies enable unauthorized subscription to SNS topics, leading to data breaches. SNS topics facilitate message distribution; misconfiguration allowing any principal to subscribe exposes sensitive data within those messages to attackers. Untrusted entities can gain access, potentially compromising sensitive information. The service allows granular control over subscriptions using policies. Failing to restrict subscriptions to only authorized principals creates a significant security risk. Attackers could subscribe to topics, intercepting sensitive data transmitted via SNS. This compromises data confidentiality and integrity. The impact of this misconfiguration includes unauthorized access to sensitive data transmitted through the SNS topic. This could lead to data breaches, regulatory non-compliance, and reputational damage. Implementing least privilege ensures only authorized entities can access sensitive information. Mitigate this risk by meticulously reviewing and restricting SNS topic policies. Ensure only explicitly trusted principals, identified by ARN (Amazon Resource Name), are granted 'Subscribe' permission. Regularly audit topic policies to identify and rectify overly permissive configurations. Employ the principle of least privilege to minimize the attack surface.

## Remediation

Log in to the AWS Console In the console, select the specific region from the region drop-down on the top right corner, for which the alert is generated. Navigate to the 'Simple Notification Service' dashboard Go to 'Topics', from the left panel Select the reported SNS topic Click on the 'Edit' button from the top options bar On the edit page go to the 'Access Policy - optional' section Add the restrictive 'Condition' statement to the JSON editor to specify who can subscribe to this topic. Click on 'Save changes'
