# AWS Log metric filter and alarm does not exist for disabling or scheduled deletion of customer created CMKs
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: CLOUDWATCH_LOG_GROUP_METRIC_FILTER
Clouds: AWS
FID: 60000390
FType: AWS Log metric filter and alarm does not exist for disabling or scheduled deletion of customer created CMKs
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-log-metric-filter-and-alarm-does-not-exist-for-disabling-or-scheduled-deletion-of-customer

## Description

Unmonitored state changes for customer-managed encryption keys pose a significant security misconfiguration. A lack of log metric filters and alarms for key disabling or scheduled deletion events creates operational blind spots and potential data inaccessibility for critical encrypted data. Customer Master Keys (CMKs) are central to data encryption, and their lifecycle events are critical. Without proper monitoring via log metric filters, these crucial state changes can go undetected. An attacker could disable or schedule deletion of CMKs, rendering encrypted data inaccessible, disrupting operations, or causing permanent data loss if not addressed swiftly. This misconfiguration can result in severe operational disruption and potential data loss. If CMKs are disabled or deleted without awareness, all data encrypted by those keys becomes unrecoverable, leading to compliance failures and financial impact. Establishing metric filters provides immediate alerts, enabling rapid response to unauthorized or accidental key state changes, preserving data accessibility and integrity. To mitigate this misconfiguration, implement CloudWatch log metric filters and alarms to detect disabling or scheduled deletion events. These should trigger notifications to security and operations teams, ensuring timely review and action. This proactive monitoring helps maintain data accessibility and prevents service interruptions caused by unmonitored CMK state alterations, reinforcing a robust encryption key management strategy.

## Remediation

Sign in to AWS Console Navigate to CloudWatch dashboard Click on 'Log groups' in the 'Logs' section (Left panel) Select the log group created for your CloudTrail trail event logs (CloudTrail should be multi trail enabled with all management events captured) and click 'Create Metric Filter' button. In 'Define Logs Metric Filter' page, add 'Filter pattern' value as { ($.eventSource = kms.amazonaws.com) && (($.eventName=DisableKey)||($.eventName=ScheduleKeyDeletion)) } and Click on 'Assign Metric' In 'Create Metric Filter and Assign a Metric' page, Choose Filter Name, Metric Details parameter according to your requirement and click on 'Create Filter' Click on 'Create Alarm', In Step 1 specify metric details and conditions details as required and click on 'Next' In Step 2 Select an SNS topic either by creating a new topic or use existing SNS topic/ARN and click on 'Next' In Step 3 Select name and description to alarm and click on 'Next' In Step 4 Preview your data entered and click on 'Create Alarm'
