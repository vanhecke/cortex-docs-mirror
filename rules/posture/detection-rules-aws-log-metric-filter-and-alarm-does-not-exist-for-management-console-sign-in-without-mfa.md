# AWS Log metric filter and alarm does not exist for management console sign-in without MFA
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: CLOUDWATCH_LOG_GROUP_METRIC_FILTER
Clouds: AWS
FID: 60000947
FType: AWS Log metric filter and alarm does not exist for management console sign-in without MFA
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-log-metric-filter-and-alarm-does-not-exist-for-management-console-sign-in-without-mfa

## Description

Lack of a log metric filter and alarm for management console sign-ins without multi-factor authentication (MFA) leaves unauthorized access attempts undetected. A log metric filter in the monitoring service scans log data for specific patterns, and an alarm triggers alerts based on defined thresholds. Without establishing these controls for management console sign-ins lacking MFA, any successful or attempted unauthorized access leveraging compromised credentials may go unnoticed. This oversight significantly increases the window of opportunity for attackers to exploit an account, leading to deeper compromise. The misconfiguration of not having a log metric filter and alarm for console sign-ins without MFA can result in severe consequences, including account compromise, data exfiltration, or unauthorized resource manipulation. Establishing this monitoring mechanism provides crucial visibility into potentially malicious activity. Early detection of such events is vital for rapidly responding to security incidents and minimizing their impact. To mitigate this risk, it is recommended to implement a log metric filter that identifies management console sign-in events not protected by MFA. Subsequently, configure an alarm to trigger notifications when such events occur. This practice ensures that all attempts or successful console sign-ins bypassing MFA are promptly flagged, enabling security teams to investigate and respond swiftly to potential security breaches.

## Remediation

Sign in to the AWS Console. Navigate to the CloudWatch dashboard. Click on 'Log groups' in the 'Logs' section (Left panel) Select the log group created for your CloudTrail trail event logs (Cloudtrail should be multi-trail enabled with all Management Events captured) and click the Actions Dropdown Button -> Click 'Create Metric Filter' button. In the 'Define Pattern' page, add the 'Filter pattern' value as { ($.eventName = "ConsoleLogin") && ($.additionalEventData.MFAUsed != "Yes") && ($.userIdentity.type = "IAMUser") && ($.responseElements.ConsoleLogin = "Success") } and Click on 'NEXT'. In the 'Assign Metric' page, Choose Filter Name, and Metric Details parameter according to your requirement and click on 'Next'. Under the ‘Review and Create' page, Review details and click 'Create Metric Filter’. To create an alarm based on a log group-metric filter, Refer to the below link https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Create_alarm_log_group_metric_filter.html
