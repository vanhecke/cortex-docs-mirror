# AWS Log metric filter and alarm does not exist for Network gateways changes
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: CLOUDWATCH_LOG_GROUP_METRIC_FILTER
Clouds: AWS
FID: 60000394
FType: AWS Log metric filter and alarm does not exist for Network gateways changes
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-log-metric-filter-and-alarm-does-not-exist-for-network-gateways-changes

## Description

Lack of a log metric filter and alarm for network gateway changes represents a critical security misconfiguration, enabling unauthorized alterations to go undetected and potentially compromising network perimeter integrity. Network gateways manage critical ingress and egress traffic flows within an environment. Without a dedicated log metric filter and alarm, any modification, whether malicious or accidental, to these gateways remains unmonitored. This absence of oversight could allow an attacker, upon gaining access, to reconfigure routing paths, divert sensitive data, or establish unauthorized communication channels, bypassing existing security controls. The impact of such an unmonitored misconfiguration includes potential data exfiltration, unauthorized network access, and significant disruption to operations due to compromised traffic routing. Proactive monitoring of network gateway changes is essential for maintaining a strong security posture, ensuring that all traffic adheres to approved paths and preventing undetected malicious activities. To mitigate this risk, establish a log metric filter to specifically identify events associated with network gateway modifications, such as route table updates, gateway creations, or deletions. Couple this filter with an alarm that notifies security operations center personnel instantly upon detection, facilitating rapid response and investigation of any anomalous changes.

## Remediation

Sign in to AWS Console Navigate to CloudWatch dashboard Click on 'Log groups' in the 'Logs' section (Left panel) Select the log group created for your CloudTrail trail event logs (CloudTrail should be multi trail enabled with all management events captured) and click 'Create Metric Filter' button. In 'Define Logs Metric Filter' page, add 'Filter pattern' value as { ($.eventName = CreateCustomerGateway) || ($.eventName = DeleteCustomerGateway) || ($.eventName = AttachInternetGateway) || ($.eventName = CreateInternetGateway) || ($.eventName = DeleteInternetGateway) || ($.eventName = DetachInternetGateway) } and Click on 'Assign Metric' In 'Create Metric Filter and Assign a Metric' page, Choose Filter Name, Metric Details parameter according to your requirement and click on 'Create Filter' Click on 'Create Alarm', In Step 1 specify metric details and conditions details as required and click on 'Next' In Step 2 Select an SNS topic either by creating a new topic or use existing SNS topic/ARN and click on 'Next' In Step 3 Select name and description to alarm and click on 'Next' In Step 4 Preview your data entered and click on 'Create Alarm'
