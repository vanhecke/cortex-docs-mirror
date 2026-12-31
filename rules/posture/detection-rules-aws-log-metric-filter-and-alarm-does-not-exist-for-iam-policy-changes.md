# AWS Log metric filter and alarm does not exist for IAM policy changes
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: CLOUDWATCH_LOG_GROUP_METRIC_FILTER
Clouds: AWS
FID: 60000388
FType: AWS Log metric filter and alarm does not exist for IAM policy changes
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-log-metric-filter-and-alarm-does-not-exist-for-iam-policy-changes

## Description

Lack of a AWS log metric filter and alarm for Identity and Access Management (IAM) policy changes creates a critical blind spot. This hinders real-time detection of unauthorized modifications to authentication and authorization controls. AWS IAM policies govern access to resources and permitted actions. Without a dedicated log metric filter and alarm, unauthorized modifications can go unnoticed. An attacker exploiting a misconfiguration could alter IAM policies to gain elevated privileges or disable security logging. This allows them to access sensitive data, compromise critical infrastructure, or maintain persistence without immediate detection. Undetected IAM policy changes can lead to widespread unauthorized access, data breaches, and resource manipulation, compromising the principles of least privilege. Robust monitoring provides an essential early warning system, enabling security teams to quickly identify and respond to malicious or erroneous alterations, preserving access control integrity. Mitigation requires establishing a comprehensive logging and alerting strategy. Configure log metric filters to specifically monitor events related to IAM policy modifications, triggering alarms whenever an IAM policy is created, updated, or deleted. This proactive measure ensures security operations personnel are immediately notified of any changes, enabling swift investigation and remediation to prevent privilege escalation or security incidents. NOTE: This rule will trigger issue if you have at least one Cloudtrail with the multi trial is enabled, Logs all management events in your account and is not set with specific log metric filter and alarm.

## Remediation

Sign in to AWS Console Navigate to CloudWatch dashboard Click on 'Log groups' in the 'Logs' section (Left panel) Select the log group created for your CloudTrail trail event logs (CloudTrail should be multi trail enabled with all management events captured) and click 'Create Metric Filter' button. In 'Define Logs Metric Filter' page, add 'Filter pattern' value as { ($.eventName=DeleteGroupPolicy)||($.eventName=DeleteRolePolicy)||($.eventName=DeleteUserPolicy)||($.eventName=PutGroupPolicy)||($.eventName=PutRolePolicy)||($.eventName=PutUserPolicy)||($.eventName=CreatePolicy)||($.eventName=DeletePolicy)||($.eventName=CreatePolicyVersion)||($.eventName=DeletePolicyVersion)||($.eventName=AttachRolePolicy)||($.eventName=DetachRolePolicy)||($.eventName=AttachUserPolicy)||($.eventName=DetachUserPolicy)||($.eventName=AttachGroupPolicy)||($.eventName=DetachGroupPolicy) } and Click on 'Assign Metric' In 'Create Metric Filter and Assign a Metric' page, Choose Filter Name, Metric Details parameter according to your requirement and click on 'Create Filter' Click on 'Create Alarm', In Step 1 specify metric details and conditions details as required and click on 'Next' In Step 2 Select an SNS topic either by creating a new topic or use existing SNS topic/ARN and click on 'Next' In Step 3 Select name and description to alarm and click on 'Next' In Step 4 Preview your data entered and click on 'Create Alarm'
