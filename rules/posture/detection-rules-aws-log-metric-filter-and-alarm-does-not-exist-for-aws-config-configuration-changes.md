# AWS Log metric filter and alarm does not exist for AWS Config configuration changes
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: CLOUDWATCH_LOG_GROUP_METRIC_FILTER
Clouds: AWS
FID: 60000392
FType: AWS Log metric filter and alarm does not exist for AWS Config configuration changes
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-log-metric-filter-and-alarm-does-not-exist-for-aws-config-configuration-changes

## Description

Lack of a log metric filter and alarm for AWS Config configuration changes hinders the ability to detect unauthorized modifications to critical security services, thereby compromising continuous visibility over resource configurations within the environment. An adversary could exploit this misconfiguration by modifying service configurations to disable security checks or alter data retention policies. Such actions could effectively mask their subsequent malicious activities, making it challenging to identify and respond to breaches in a timely manner. The impact of this misconfiguration is a significant reduction in visibility and control over security-critical service configurations. Undetected changes can lead to compliance violations, unauthorized access, or resource compromise without immediate alert. Establishing robust monitoring ensures that any unauthorized or accidental modifications are immediately flagged, enabling rapid incident response and maintaining the integrity of the environment's security posture. To mitigate this risk, implement a log metric filter in CloudWatch Logs specifically designed to capture AWS Config configuration change events. Create an alarm associated with this filter to trigger notifications when such events are detected. Regularly review these monitoring controls to ensure their continued effectiveness.

## Remediation

Sign in to AWS Console Navigate to CloudWatch dashboard Click on 'Log groups' in the 'Logs' section (Left panel) Select the log group created for your CloudTrail trail event logs (CloudTrail should be multi trail enabled with all management events captured) and click 'Create Metric Filter' button. In 'Define Logs Metric Filter' page, add 'Filter pattern' value as { ($.eventSource = config.amazonaws.com) && (($.eventName=StopConfigurationRecorder)||($.eventName=DeleteDeliveryChannel)||($.eventName=PutDeliveryChannel)||($.eventName=PutConfigurationRecorder)) } and Click on 'Assign Metric' In 'Create Metric Filter and Assign a Metric' page, Choose Filter Name, Metric Details parameter according to your requirement and click on 'Create Filter' Click on 'Create Alarm', In Step 1 specify metric details and conditions details as required and click on 'Next' In Step 2 Select an SNS topic either by creating a new topic or use existing SNS topic/ARN and click on 'Next' In Step 3 Select name and description to alarm and click on 'Next' In Step 4 Preview your data entered and click on 'Create Alarm'
