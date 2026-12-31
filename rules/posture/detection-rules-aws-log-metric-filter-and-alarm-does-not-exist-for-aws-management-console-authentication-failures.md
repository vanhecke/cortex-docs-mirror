# AWS Log metric filter and alarm does not exist for AWS management console authentication failures
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: CLOUDWATCH_LOG_GROUP_METRIC_FILTER
Clouds: AWS
FID: 60000386
FType: AWS Log metric filter and alarm does not exist for AWS management console authentication failures
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-log-metric-filter-and-alarm-does-not-exist-for-aws-management-console-authentication-failures

## Description

Unmonitored management console authentication failures represent a significant security misconfiguration, delaying detection of potential brute-force attacks or unauthorized access attempts. Without a log metric filter and alarm for failed management console logins, malicious actors can perform brute-force attacks on user accounts without immediate detection. This misconfiguration allows attackers to repeatedly attempt credential guessing, increasing their chances of successful unauthorized access. Such unmonitored activity extends the window for an attacker to gain a foothold, potentially leading to data exfiltration, privilege escalation, or resource manipulation. The impact of this misconfiguration includes delayed detection of suspicious activities, increased risk of account compromise, and hindered incident response capabilities. Crucial forensic indicators, such as source IP addresses of failed attempts, remain unalerted. Establishing a metric filter and alarm provides timely notification of repeated login failures, offering an early warning system to defend against account takeover and initiate proactive security measures. To mitigate this risk, configure a log metric filter to specifically track 'ConsoleLogin' events where 'responseElements.ConsoleLogin' indicates a failure. Subsequently, establish an alarm that triggers when the frequency of these failed authentication attempts surpasses a defined threshold within a set timeframe. This alarm should promptly alert security operations personnel to investigate and respond to potential threats.

## Remediation

Sign in to AWS Console Navigate to CloudWatch dashboard Click on 'Log groups' in the 'Logs' section (Left panel) Select the log group created for your CloudTrail trail event logs (Cloudtrail should be multi trail enabled with all Management Events captured) and click 'Create Metric Filter' button. In 'Define Logs Metric Filter' page, add 'Filter pattern' value as { ($.eventName = ConsoleLogin) && ($.errorMessage = "Failed authentication") } and Click on 'Assign Metric' In 'Create Metric Filter and Assign a Metric' page, Choose Filter Name, Metric Details parameter according to your requirement and click on 'Create Filter' Click on 'Create Alarm', In Step 1, specify metric details and conditions details as required and click on 'Next' In Step 2, Select an SNS topic either by creating a new topic or use existing SNS topic/ARN and click on 'Next' In Step 3, Select name and description to alarm and click on 'Next' In Step 4, Preview your data entered and click on 'Create Alarm'
