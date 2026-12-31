# AWS Log metric filter and alarm does not exist for AWS Security group changes
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: CLOUDWATCH_LOG_GROUP_METRIC_FILTER
Clouds: AWS
FID: 60000945
FType: AWS Log metric filter and alarm does not exist for AWS Security group changes
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-log-metric-filter-and-alarm-does-not-exist-for-aws-security-group-changes

## Description

Unmonitored modifications to AWS security group configurations represent a significant misconfiguration, potentially allowing unauthorized access to critical resources or exposing sensitive data to the public internet without detection. AWS network security groups function as virtual firewalls, controlling inbound and outbound traffic for cloud resources. A lack of a log metric filter and alarm for changes to these groups means that any unauthorized modifications, such as opening critical ports or altering access rules, will go unnoticed, creating a blind spot that attackers can exploit to bypass established security controls and gain illicit entry or exfiltrate data. This misconfiguration can lead to severe impacts, including data breaches, compromised systems, regulatory non-compliance, and significant financial losses. Prompt detection of unauthorized changes is crucial for maintaining the integrity of network access controls and ensuring continuous adherence to security best practices. To mitigate this risk, implement a robust log metric filter and configure an alarm specifically for security group changes. This involves establishing alerts for events related to security group modifications, ensuring immediate notification upon any alteration, and enabling rapid response to potential security incidents.

## Remediation

Sign in to the AWS Console. Navigate to the CloudWatch dashboard. Click on 'Log groups' in the 'Logs' section (Left panel) Select the log group created for your CloudTrail trail event logs (Cloudtrail should be multi-trail enabled with all Management Events captured) and click the Actions Dropdown Button -> Click 'Create Metric Filter' button. In the 'Define Pattern' page, add the 'Filter pattern' value as { ($.eventName = AuthorizeSecurityGroupIngress) || ($.eventName = AuthorizeSecurityGroupEgress) ($.eventName = RevokeSecurityGroupIngress) ($.eventName = RevokeSecurityGroupEgress) ($.eventName = CreateSecurityGroup) ($.eventName = DeleteSecurityGroup) } and Click on 'NEXT'. In the 'Assign Metric' page, Choose Filter Name, and Metric Details parameter according to your requirement and click on 'Next'. Under the ‘Review and Create' page, Review the details and click 'Create Metric Filter’. To create an alarm based on a log group-metric filter, Refer to the below link https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Create_alarm_log_group_metric_filter.html
