# AWS Log metric filter and alarm does not exist for CloudTrail configuration changes
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: CLOUDWATCH_LOG_GROUP_METRIC_FILTER
Clouds: AWS
FID: 60000389
FType: AWS Log metric filter and alarm does not exist for CloudTrail configuration changes
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-log-metric-filter-and-alarm-does-not-exist-for-cloudtrail-configuration-changes

## Description

Lack of robust monitoring for CloudTrail configuration changes significantly compromises an organization's security posture by hindering the detection of malicious activities. CloudTrail is a critical service that provides a record of actions taken by a user, role, or a service. Not establishing proper monitoring for CloudTrail configuration changes creates a significant misconfiguration. An attacker gaining control of an account could disable or alter CloudTrail logging, thereby obscuring their malicious activities. This enables them to perform unauthorized actions, exfiltrate data, or deploy resources without leaving an auditable trace, leading to an undetected compromise. The impact of this misconfiguration is severe, potentially resulting in a complete loss of audit visibility, impeding forensic investigations, and making incident response nearly impossible. Without timely alerts, an attacker could maintain persistence and and operate undetected for extended periods. Implementing a metric filter and alarm ensures the integrity of audit trails, which is crucial for compliance and effective security operations. To mitigate this risk, it is essential to establish a log metric filter and alarm to monitor for any changes to CloudTrail configurations. This includes events like stopping logging, deleting trails, or modifying log delivery settings. Configuring alerts to notify security teams immediately upon detection of such changes is a crucial best practice for maintaining continuous visibility.

## Remediation

Sign in to AWS Console Navigate to CloudWatch dashboard Click on 'Log groups' in the 'Logs' section (Left panel) Select the log group created for your CloudTrail trail event logs (CloudTrail should be multi trail enabled with all management events captured) and click 'Create Metric Filter' button. In 'Define Logs Metric Filter' page, add 'Filter pattern' value as { ($.eventName = CreateTrail) || ($.eventName = UpdateTrail) || ($.eventName = DeleteTrail) || ($.eventName = StartLogging) || ($.eventName = StopLogging) } and Click on 'Assign Metric' In 'Create Metric Filter and Assign a Metric' page, Choose Filter Name, Metric Details parameter according to your requirement and click on 'Create Filter' Click on 'Create Alarm', In Step 1 specify metric details and conditions details as required and click on 'Next' In Step 2 Select an SNS topic either by creating a new topic or use existing SNS topic/ARN and click on 'Next' In Step 3 Select name and description to alarm and click on 'Next' In Step 4 Preview your data entered and click on 'Create Alarm'
