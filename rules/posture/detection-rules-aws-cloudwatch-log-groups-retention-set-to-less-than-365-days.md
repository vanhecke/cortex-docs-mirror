# AWS CloudWatch log groups retention set to less than 365 days
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: CLOUDWATCH_LOG_GROUP
Clouds: AWS
FID: 60001457
FType: AWS CloudWatch log groups retention set to less than 365 days
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-cloudwatch-log-groups-retention-set-to-less-than-365-days

## Description

AWS CloudWatch log groups with retention periods shorter than 365 days pose a significant security risk. This misconfiguration can lead to incomplete audit trails and hinder incident response capabilities. CloudWatch Logs store crucial operational and security data from various AWS services. Setting a retention period of less than one year limits the historical data available for security analysis, potentially obscuring malicious activity or making compliance audits challenging. Attackers might exploit this reduced visibility to remain undetected for longer periods, compromising sensitive data or systems. The impact of this misconfiguration includes an inability to meet compliance requirements, hindering investigations into security incidents, and making it difficult to identify and respond to threats effectively. Maintaining a minimum 365-day retention policy allows for thorough security monitoring, incident response, and compliance audits. To mitigate this risk, ensure all CloudWatch log groups have a retention period of at least 365 days. Regularly review and update log group retention settings to maintain sufficient historical data for security and compliance purposes. Implement automated monitoring to alert on any log groups with retention periods falling below the defined threshold.

## Remediation

To change the log retention setting, perform the following actions: Sign into the AWS console In the console, select the specific region from region drop down on the top right corner, for which the alert is generated Navigate to 'CloudWatch Dashboard' by selecting 'CloudWatch' under the 'Management & Governance' in All services In the navigation pane, choose 'Log groups' under the 'Logs' section Select the log group that is reported and select 'Edit retention setting(s)' under the 'Actions' drop-down In 'Retention setting', for 'Expire events after', choose a log retention value either 'Never expire' or the value more than 365 days according to your business requirements Choose 'Save'
