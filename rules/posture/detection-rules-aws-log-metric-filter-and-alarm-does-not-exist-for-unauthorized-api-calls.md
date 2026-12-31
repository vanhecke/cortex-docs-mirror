# AWS Log metric filter and alarm does not exist for unauthorized API calls
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: CLOUDWATCH_LOG_GROUP_METRIC_FILTER
Clouds: AWS
FID: 60000387
FType: AWS Log metric filter and alarm does not exist for unauthorized API calls
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-log-metric-filter-and-alarm-does-not-exist-for-unauthorized-api-calls

## Description

Lack of AWS Log metric filter and alarm for unauthorized API calls prevents timely detection of potential security breaches and operational issues across the environment. This misconfiguration leaves critical actions unobserved, increasing the risk of undetected malicious activity or application errors. CloudTrail records all API calls, and without a specific log metric filter and alarm for unauthorized API calls, malicious actors could perform unauthorized actions, manipulate resources, or exfiltrate data without immediate notice. This misconfiguration allows potential attackers to operate undetected, increasing the window for compromise and damage by failing to alert security teams to suspicious access attempts. The impact of this misconfiguration includes delayed incident response, potential data loss, service disruption, and compliance failures. Establishing metric filters and alarms for unauthorized API calls ensures real-time alerting, enabling security teams to promptly investigate and respond to suspicious activities, thereby reducing the blast radius of an attack. Implement CloudWatch Logs metric filters to detect 'UnauthorizedOperation' or 'AccessDenied' errors within CloudTrail logs. Configure CloudWatch alarms to trigger notifications when the threshold for these unauthorized calls is exceeded. This proactive measure provides immediate visibility into attempted unauthorized access, facilitating swift mitigation and strengthening overall security posture.

## Remediation

Sign in to AWS Console Navigate to CloudWatch dashboard Click on 'Log groups' in the 'Logs' section (Left panel) Select the log group created for your CloudTrail trail event logs (CloudTrail should be multi trail enabled with all management events captured) and click 'Create Metric Filter' button. In 'Define Logs Metric Filter' page, add 'Filter pattern' value as { ($.errorCode = "*UnauthorizedOperation") || ($.errorCode = "AccessDenied*") } and Click on 'Assign Metric' In 'Create Metric Filter and Assign a Metric' page, Choose Filter Name, Metric Details parameter according to your requirement and click on 'Create Filter' Click on 'Create Alarm', In Step 1 specify metric details and conditions details as required and click on 'Next' In Step 2 Select an SNS topic either by creating a new topic or use existing SNS topic/ARN and click on 'Next' In Step 3 Select name and description to alarm and click on 'Next' In Step 4 Preview your data entered and click on 'Create Alarm'
