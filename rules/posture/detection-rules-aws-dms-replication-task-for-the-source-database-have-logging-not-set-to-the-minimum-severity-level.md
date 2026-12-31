# AWS DMS replication task for the source database have logging not set to the minimum severity level
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_DATABASE_MIGRATION_SERVICE_REPLICATION_TASK
Clouds: AWS
FID: 60000943
FType: AWS DMS replication task for the source database have logging not set to the minimum severity level
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-dms-replication-task-for-the-source-database-have-logging-not-set-to-the-minimum-severity-level

## Description

Insufficient logging on AWS Database Migration Service (DMS) replication tasks allows attackers to exploit potential data breaches or misconfigurations undetected. This weakens the ability to monitor, troubleshoot, and maintain data integrity during database migrations. AWS DMS replication tasks, specifically 'SOURCE_CAPTURE' and 'SOURCE_UNLOAD', require detailed logging for comprehensive monitoring and auditing. Without adequate logging at a minimum severity level of 'LOGGER_SEVERITY_DEFAULT', security incidents, data corruption, or performance issues may go unnoticed, increasing the risk of successful attacks and data loss. Lack of logging hinders effective incident response and compliance efforts. The impact of this misconfiguration includes compromised data integrity, inability to detect and respond to security incidents promptly, and potential non-compliance with regulatory requirements. Maintaining detailed logs allows for thorough post-incident analysis, facilitates faster resolution of issues, and supports compliance audits. A minimum logging level ensures sufficient information is captured for effective monitoring and troubleshooting. To mitigate this, configure all AWS DMS replication tasks to enable logging and set the minimum severity level to 'LOGGER_SEVERITY_DEFAULT' for both 'SOURCE_CAPTURE' and 'SOURCE_UNLOAD'. Regularly review logs for suspicious activity and implement a robust logging monitoring system to proactively identify and address potential issues. Ensure logs are securely stored and accessible for analysis and auditing purposes.

## Remediation

Manual steps: AWS Database Migration Service Replication Task - Manual remediation steps: To enable logging for Source capture and Source Unload DMS replicatation tasks log components during migration: Log in to the AWS Management Console In the console, select the specific region from the region drop-down in the top right corner, for which the alert is generated Navigate to 'Migration & Transfer' from the 'Services' dropdown and select 'Database Migration Service' In the navigation panel, under 'Migrate data', click on 'Database migration tasks' Select the reported replication task and choose 'Modify' from the 'Actions' dropdown on the right Under the 'Task settings' section, enable 'Turn on CloudWatch logs' under 'Task logs' Set the log component severity for both 'Source capture' and 'Source Unload' components to 'Default' or greater according to your business requirements Click 'Save' to save the changes
