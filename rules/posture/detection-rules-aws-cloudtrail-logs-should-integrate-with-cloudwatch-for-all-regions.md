# AWS CloudTrail logs should integrate with CloudWatch for all regions
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: CLOUDTRAIL_TRAIL
Clouds: AWS
FID: 60000068
FType: AWS CloudTrail logs should integrate with CloudWatch for all regions
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-cloudtrail-logs-should-integrate-with-cloudwatch-for-all-regions

## Description

AWS CloudTrail logs not integrated with CloudWatch across all regions present a significant security risk. Lack of real-time log analysis hinders immediate threat detection and response. CloudTrail uses S3 for log storage, offering durability but lacking real-time capabilities. CloudWatch integration enables immediate analysis of events, crucial for identifying suspicious activities like unauthorized access attempts or data breaches. Without this integration, attackers could exploit delayed log analysis to remain undetected for extended periods. Delayed log analysis severely limits incident response time, increasing the potential impact of successful attacks. Real-time monitoring via CloudWatch Logs allows for proactive threat detection and faster remediation, minimizing potential data loss and reputational damage. This best practice enhances security posture by enabling quicker identification and response to security incidents. To mitigate this risk, ensure all AWS CloudTrail trails are configured to forward logs to CloudWatch Logs for all regions. Regularly verify this configuration to maintain continuous monitoring and ensure no regions are inadvertently excluded.

## Remediation

Sign into AWS and navigate to CloudTrail service. Click on Trail in the left menu navigation and choose the reported cloudtrail. Go to CloudWatch Logs section and click Edit. Check the box to Enabled on CloudWatch Logs section. Define a new or select an existing log group name. Define a new or select an existing IAM Role that allows CloudTrail to deliver logs to the CloudWatch Logs stream and click Save changes to complete the process.
