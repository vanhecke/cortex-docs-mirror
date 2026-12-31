# AWS DMS replication task for the target database have logging not set to the minimum severity level
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_DATABASE_MIGRATION_SERVICE_REPLICATION_TASK
Clouds: AWS
FID: 60000946
FType: AWS DMS replication task for the target database have logging not set to the minimum severity level
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-dms-replication-task-for-the-target-database-have-logging-not-set-to-the-minimum-severity-level

## Description

Insufficient logging on AWS DMS replication tasks for target databases increases the risk of undetected errors and security breaches. This misconfiguration hinders monitoring, troubleshooting, and auditing capabilities, impacting data integrity and compliance. AWS Database Migration Service (DMS) replication tasks utilize logging for TARGET_APPLY and TARGET_LOAD components to track data application and loading. Without adequate logging at a minimum severity level of LOGGER_SEVERITY_DEFAULT, crucial events may go unnoticed, potentially leading to data corruption, unauthorized access, or compliance violations. Attackers could exploit undetected errors to compromise the target database. The impact of this misconfiguration includes compromised data integrity, difficulty in identifying and resolving issues, and potential non-compliance with security and auditing standards. Comprehensive logging provides a crucial audit trail for security investigations and facilitates timely remediation of problems. It's essential for maintaining data integrity and complying with regulatory requirements. To mitigate this, ensure all AWS DMS replication tasks have logging enabled with a minimum severity level of LOGGER_SEVERITY_DEFAULT for both TARGET_APPLY and TARGET_LOAD. Regularly review logs for any suspicious activity.

## Remediation

To enable logging for Target Apply and Target Load DMS replication tasks log component during migration: Log in to the AWS Management Console In the console, select the specific region from the region drop-down in the top right corner, for which the alert is generated Navigate to 'Migration & Transfer' from the 'Services' dropdown and select 'Database Migration Service' In the navigation panel, under 'Migrate data', click on 'Database migration tasks' Select the reported replication task and choose 'Modify' from the 'Actions' dropdown on the right Under the 'Task settings' section, enable 'Turn on CloudWatch logs' under 'Task logs' Set the log component severity for both 'Target apply' and 'Target Load' components to 'Default' or greater according to your business requirements Click 'Save' to save the changes
