# AWS Log metric filter and alarm does not exist for VPC changes
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: CLOUDWATCH_LOG_GROUP_METRIC_FILTER
Clouds: AWS
FID: 60000396
FType: AWS Log metric filter and alarm does not exist for VPC changes
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-log-metric-filter-and-alarm-does-not-exist-for-vpc-changes

## Description

Unmonitored changes to Virtual Private Cloud (VPC) configurations present a significant security misconfiguration. Without proper alerting, modifications to network settings can go unnoticed, potentially exposing internal resources to unauthorized access and weakening the overall security posture. The Virtual Private Cloud service enables the creation of isolated network environments. Failing to establish a log metric filter and alarm for 'VPC changes' means any modification, such as route table updates or security group alterations, lacks immediate oversight. This absence of monitoring could allow an attacker to reconfigure network access, bypassing existing controls to reach sensitive assets or establish persistence. The impact of this misconfiguration includes potential unauthorized data access, service disruption, or full network compromise. A proactive approach to monitoring 'VPC changes' is crucial as it provides real-time visibility into network modifications, allowing for rapid detection and response to anomalous activities that could indicate a breach attempt or an accidental exposure. To mitigate this risk, implement a robust logging strategy that includes creating specific log metric filters for all 'VPC changes'. Configure alarms to trigger notifications for these filtered events, ensuring that security teams are immediately alerted to any network configuration modifications within the Virtual Private Cloud environment, thereby enabling prompt investigation and remediation.

## Remediation

Sign in to AWS Console Navigate to CloudWatch dashboard Click on 'Log groups' in the 'Logs' section (Left panel) Select the log group created for your CloudTrail trail event logs (CloudTrail should be multi trail enabled with all management events captured) and click 'Create Metric Filter' button. In 'Define Logs Metric Filter' page, add 'Filter pattern' value as { ($.eventName = CreateVpc) || ($.eventName = DeleteVpc) || ($.eventName = ModifyVpcAttribute) || ($.eventName = AcceptVpcPeeringConnection) || ($.eventName = CreateVpcPeeringConnection) || ($.eventName = DeleteVpcPeeringConnection) || ($.eventName = RejectVpcPeeringConnection) || ($.eventName = AttachClassicLinkVpc) || ($.eventName = DetachClassicLinkVpc) || ($.eventName = DisableVpcClassicLink) || ($.eventName = EnableVpcClassicLink) } and Click on 'Assign Metric' In 'Create Metric Filter and Assign a Metric' page, Choose Filter Name, Metric Details parameter according to your requirement and click on 'Create Filter' Click on 'Create Alarm', In Step 1 specify metric details and conditions details as required and click on 'Next' In Step 2 Select an SNS topic either by creating a new topic or use existing SNS topic/ARN and click on 'Next' In Step 3 Select name and description to alarm and click on 'Next' In Step 4 Preview your data entered and click on 'Create Alarm'
