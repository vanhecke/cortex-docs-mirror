# AWS Log metric filter and alarm does not exist for usage of root account
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: CLOUDWATCH_LOG_GROUP_METRIC_FILTER
Clouds: AWS
FID: 60000840
FType: AWS Log metric filter and alarm does not exist for usage of root account
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-log-metric-filter-and-alarm-does-not-exist-for-usage-of-root-account

## Description

Lack of log metric filters and alarms for root account usage represents a critical misconfiguration, preventing timely detection of highly privileged activities that could lead to unauthorized operations. The root account possesses superuser privileges, capable of performing any action within the cloud environment. Failing to establish a log metric filter and alarm for root account logins means that any unauthorized access or use of this account will go unnoticed, potentially leading to a complete compromise. This misconfiguration could allow malicious actors to operate undetected, escalating privileges or deploying harmful resources without immediate detection. The impact of unmonitored root account activity is severe, ranging from data exfiltration and service disruption to complete resource takeover. Without timely alerts, it becomes impossible to react swiftly to malicious actions, leading to significant financial, reputational, and operational damage. Continuous monitoring provides immediate visibility into critical activities, enabling rapid incident response and reducing attack surface. To mitigate this misconfiguration, implement a CloudTrail log metric filter specifically for root account usage events. Configure an alarm to trigger notifications immediately upon detection of any root account activity. This best practice establishes a robust detection mechanism, reducing the window of opportunity for attackers and enhancing the overall security posture.

## Remediation

Sign in to the AWS Console. Navigate to the CloudWatch dashboard. Click on 'Log groups' in the 'Logs' section (Left panel) Select the log group created for your CloudTrail trail event logs (Cloudtrail should be multi-trail enabled with all Management Events captured) and click the Actions Dropdown Button -> Click 'Create Metric Filter' button. In the 'Define Pattern' page, add the 'Filter pattern' value as { $.userIdentity.type = "Root" && $.userIdentity.invokedBy NOT EXISTS && $.eventType != "AwsServiceEvent" } and Click on 'NEXT'. In the 'Assign Metric' page, Choose Filter Name, and Metric Details parameter according to your requirement and click on 'Next'. Under the ‘Review and Create' page, Review details and click 'Create Metric Filter’. To create an alarm based on a log group-metric filter, Refer to the below link https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Create_alarm_log_group_metric_filter.html
