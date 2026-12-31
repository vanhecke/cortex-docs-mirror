# AWS Log metric filter and alarm does not exist for Network Access Control Lists (NACL) changes
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: CLOUDWATCH_LOG_GROUP_METRIC_FILTER
Clouds: AWS
FID: 60000393
FType: AWS Log metric filter and alarm does not exist for Network Access Control Lists (NACL) changes
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-log-metric-filter-and-alarm-does-not-exist-for-network-access-control-lists-nacl-changes

## Description

Lack of metric filters and alarms for Network Access Control List (NACL) changes creates a critical blind spot in network security monitoring, allowing modifications to go unnoticed. Network Access Control Lists (NACLs) function as stateless firewalls for subnets, controlling inbound and outbound traffic. Failing to monitor changes to NACL configurations means unauthorized modifications, such as opening ports or allowing traffic from untrusted IPs, could go undetected. This misconfiguration could bypass existing security controls, enabling attackers to establish command and control or exfiltrate data from internal resources. The impact of unmonitored NACL changes includes compromise of network segmentation, unauthorized access to sensitive resources, and potential data breaches. Establishing metric filters and alarms ensures prompt notification of any alteration, enabling rapid response to maintain a secure network posture and prevent unauthorized access. Implement robust logging for all management events through a centralized log service. Create specific metric filters and associate them with alarms to detect any modifications to Network Access Control Lists (NACLs). Configure these alarms to trigger immediate alerts to security operations centers (SOC) for timely investigation and remediation.

## Remediation

Sign in to AWS Console Navigate to CloudWatch dashboard Click on 'Log groups' in the 'Logs' section (Left panel) Select the log group created for your CloudTrail trail event logs (CloudTrail should be multi trail enabled with all management events captured) and click 'Create Metric Filter' button. In 'Define Logs Metric Filter' page, add 'Filter pattern' value as { ($.eventName = CreateNetworkAcl) || ($.eventName = CreateNetworkAclEntry) || ($.eventName = DeleteNetworkAcl) || ($.eventName = DeleteNetworkAclEntry) || ($.eventName = ReplaceNetworkAclEntry) || ($.eventName = ReplaceNetworkAclAssociation) } and Click on 'Assign Metric' In 'Create Metric Filter and Assign a Metric' page, Choose Filter Name, Metric Details parameter according to your requirement and click on 'Create Filter' Click on 'Create Alarm', In Step 1 specify metric details and conditions details as required and click on 'Next' In Step 2 Select an SNS topic either by creating a new topic or use existing SNS topic/ARN and click on 'Next' In Step 3 Select name and description to alarm and click on 'Next' In Step 4 Preview your data entered and click on 'Create Alarm'
