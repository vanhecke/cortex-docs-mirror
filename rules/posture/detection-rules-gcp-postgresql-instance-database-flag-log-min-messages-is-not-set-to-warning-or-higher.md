# GCP PostgreSQL instance database flag log_min_messages is not set to Warning or higher
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_SQL_DB_INSTANCE
Clouds: GCP
FID: 60000429
FType: GCP PostgreSQL instance database flag log_min_messages is not set to Warning or higher
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-postgresql-instance-database-flag-log-min-messages-is-not-set-to-warning-or-higher

## Description

Insufficient logging in GCP PostgreSQL instances exposes them to security risks. A misconfiguration where the 'log_min_messages' flag is not set or is set to an insufficient logging level prevents the recording of crucial database events. The 'log_min_messages' flag within the PostgreSQL instance configuration dictates the level of detail logged for database activity. Setting it to a low level, such as 'WARNING' or 'ERROR', limits the visibility into potential malicious activities like unauthorized access attempts or data breaches. This lack of granular logging hinders incident response and forensic analysis, making it difficult to detect and respond to security incidents effectively. The impact of this misconfiguration is a significant reduction in the organization's ability to detect and respond to security incidents. Detailed logs are crucial for security monitoring, incident investigation, and compliance auditing. Inadequate logging can lead to delayed detection of attacks, compromised data, and difficulty in meeting regulatory requirements. Setting the 'log_min_messages' flag to a higher level provides comprehensive logging for better security posture. To mitigate this, set the 'log_min_messages' flag to an appropriate level according to the organization's logging policy. Regularly review and update the logging level as needed.

## Remediation

Manual steps: Google Cloud SQL DB Instance - Manual remediation steps: Log in to the GCP console Navigate SQL Instances page Click on the reported PostgreSQL instance Click 'EDIT' NOTE: If the instance is stopped, you need to START the instance first to edit the configurations, then click on 'EDIT'. Under the 'Flags and parameters' section, click on 'ADD A DATABASE FLAG'. Choose the flag 'log_min_messages' from the drop-down menu and set the value to any of these values : warning, error, log, fatal, and panic. Click 'Save'
