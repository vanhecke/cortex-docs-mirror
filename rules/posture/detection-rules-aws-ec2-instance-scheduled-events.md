# AWS EC2 Instance Scheduled Events
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: EC2_INSTANCE
Clouds: AWS
FID: 60000230
FType: AWS EC2 Instance Scheduled Events
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-ec2-instance-scheduled-events

## Description

Unplanned AWS EC2 instance scheduled events within seven days pose a significant security risk. These events, such as reboots or terminations, can disrupt services and potentially expose sensitive data if not properly managed. AWS EC2 instances utilize scheduled events for various administrative tasks. Unexpectedly scheduled events, however, could indicate malicious activity or a misconfiguration. Lack of control over these events increases the risk of service interruptions, data loss, and potential unauthorized access if instances are improperly terminated or restarted without appropriate security measures in place. The impact of a misconfiguration leading to unplanned scheduled events includes service outages, data breaches if the instance hosts sensitive information, and potential regulatory non-compliance. Maintaining control over instance lifecycle events is crucial for ensuring operational stability and security. To mitigate this risk, regularly review all scheduled events for EC2 instances. Ensure only authorized events are scheduled. Implement monitoring to detect and alert on any unexpected or unauthorized scheduled events. Promptly investigate and remediate any detected anomalies. Regularly update security policies and procedures to reflect best practices.

## Remediation

To remediate this alert, review and follow the steps at AWS: Scheduled Events for Your Instances as needed. For more info: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/monitoring-instances-status-check_sched.html
