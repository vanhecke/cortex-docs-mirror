# AWS SNS topic with cross-account access
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: SNS_TOPIC_ATTRIBUTES
Clouds: AWS
FID: 60000557
FType: AWS SNS topic with cross-account access
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-sns-topic-with-cross-account-access

## Description

AWS Simple Notification Service (SNS) topics configured with cross-account access represent a significant security risk. Untrusted entities could gain unauthorized access to sensitive data transmitted via these topics. SNS topics facilitate communication between different AWS accounts. However, insecure cross-account access configurations allow any account to subscribe and receive messages, potentially leading to data breaches or unauthorized actions based on the information disseminated. This misconfiguration circumvents access controls and exposes sensitive data to malicious actors. The impact of this misconfiguration includes data leakage, unauthorized access to sensitive information, and potential disruption of services. Maintaining strict control over who can access SNS topics is crucial for data confidentiality and integrity. Restricting access to only trusted entities minimizes the attack surface and protects sensitive data. To mitigate this risk, explicitly define access policies for each SNS topic, granting access only to specific, trusted AWS accounts or users. Regularly review and update these policies to ensure they align with your security posture. Employ least privilege principles, granting only the necessary permissions to each entity. Monitor access logs to detect any suspicious activity.

## Remediation

Log in to the AWS Console In the console, select the specific region from the region drop-down on the top right corner, for which the alert is generated. Navigate to the 'Simple Notification Service' dashboard Go to 'Topics', from the left panel Select the reported SNS topic Click on the 'Edit' button from the top options bar On the edit page go to the 'Access Policy - optional' section In the Access Policy section, verify all ARN values in 'Principal' elements are from trusted entities; If not remove those ARN from the entry. Click on 'Save changes'
