# AWS Log metric filter and alarm does not exist for Route table changes
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: CLOUDWATCH_LOG_GROUP_METRIC_FILTER
Clouds: AWS
FID: 60000395
FType: AWS Log metric filter and alarm does not exist for Route table changes
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-log-metric-filter-and-alarm-does-not-exist-for-route-table-changes

## Description

The absence of a log metric filter and alarm for Route Table changes leaves a critical blind spot in network monitoring, allowing unauthorized alterations to go undetected. Route tables define network traffic flow within a Virtual Private Cloud. Without monitoring for changes to these tables, an attacker who gains access could maliciously redirect traffic, creating backdoors, exfiltrating data, or isolating critical resources. Such a misconfiguration allows unauthorized route modifications to bypass security controls, enabling an adversary to reroute sensitive data to an external, untrusted destination or blackhole legitimate traffic. This misconfiguration can lead to significant data breaches, denial of service, or unauthorized network access. Attackers could redirect traffic to their controlled systems, intercepting communications or launching further attacks. Establishing a metric filter and alarm ensures that any modification to route tables triggers an immediate alert, enabling rapid response and preventing potential compromise by restoring intended network paths. To mitigate this misconfiguration, implement a CloudWatch metric filter and alarm for CloudTrail events related to route table modifications. This proactive approach ensures real-time visibility into critical network infrastructure changes, maintaining network integrity and preventing unauthorized traffic rerouting.

## Remediation

Sign in to AWS Console Navigate to CloudWatch dashboard Click on 'Log groups' in the 'Logs' section (Left panel) Select the log group created for your CloudTrail trail event logs (CloudTrail should be multi trail enabled with all management events captured) and click 'Create Metric Filter' button. In 'Define Logs Metric Filter' page, add 'Filter pattern' value as { ($.eventName = CreateRoute) || ($.eventName = CreateRouteTable) || ($.eventName = ReplaceRoute) || ($.eventName = ReplaceRouteTableAssociation) || ($.eventName = DeleteRouteTable) || ($.eventName = DeleteRoute) || ($.eventName = DisassociateRouteTable) } and Click on 'Assign Metric' In 'Create Metric Filter and Assign a Metric' page, Choose Filter Name, Metric Details parameter according to your requirement and click on 'Create Filter' Click on 'Create Alarm', In Step 1 specify metric details and conditions details as required and click on 'Next' In Step 2 Select an SNS topic either by creating a new topic or use existing SNS topic/ARN and click on 'Next' In Step 3 Select name and description to alarm and click on 'Next' In Step 4 Preview your data entered and click on 'Create Alarm'
