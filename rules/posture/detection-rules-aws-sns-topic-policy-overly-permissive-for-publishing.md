# AWS SNS topic policy overly permissive for publishing
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: SNS_TOPIC_ATTRIBUTES
Clouds: AWS
FID: 60000543
FType: AWS SNS topic policy overly permissive for publishing
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-sns-topic-policy-overly-permissive-for-publishing

## Description

Overly permissive AWS Simple Notification Service (SNS) topic policies allow unauthorized entities to publish messages, potentially leading to data breaches or service disruptions. SNS topics relay messages to subscribers; a misconfigured policy granting 'Publish' access to the world allows any actor to inject malicious messages, impacting data integrity and potentially causing downstream system failures. The 'Publish' permission on an SNS topic dictates who can send messages. A misconfigured policy granting this permission broadly, such as to the wildcard '*', exposes the topic to untrusted publishers. Attackers could exploit this to inject harmful messages, causing denial-of-service, data corruption, or manipulation of subscribed systems. The impact of this misconfiguration includes compromised data integrity and system availability. Attackers can publish false data, commands, or malware, leading to significant operational disruptions and security breaches. Following the principle of least privilege, granting 'Publish' access only to explicitly authorized users or services minimizes the attack surface and improves overall security posture. To mitigate this risk, implement least privilege access control. Restrict the 'Publish' permission to only specific AWS accounts, IAM roles, or users with a demonstrated need to publish messages.

## Remediation

Log in to the AWS Console In the console, select the specific region from the region drop-down on the top right corner, for which the alert is generated. Navigate to the 'Simple Notification Service' dashboard Go to 'Topics', from the left panel Select the reported SNS topic Click on the 'Edit' button from the top options bar On the edit page go to the 'Access Policy - optional' section Add the restrictive 'Condition' statement to the JSON editor to specify who can publish messages to the topic. Click on 'Save changes'
