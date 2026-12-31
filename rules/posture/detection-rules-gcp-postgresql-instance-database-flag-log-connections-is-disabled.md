# GCP PostgreSQL instance database flag log_connections is disabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_SQL_DB_INSTANCE
Clouds: GCP
FID: 60000413
FType: GCP PostgreSQL instance database flag log_connections is disabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-postgresql-instance-database-flag-log-connections-is-disabled

## Description

Cloud SQL PostgreSQL instances with the log_connections flag disabled pose a significant security risk. Disabling this crucial logging feature hinders the ability to detect and respond to unauthorized access attempts. The log_connections flag within the PostgreSQL instance's configuration controls connection logging. Its disablement prevents recording connection attempts, successful or failed. This lack of logging makes it difficult to identify malicious actors attempting to breach the database, analyze connection patterns, and track down intrusions. Successful attacks may go unnoticed, leading to data breaches and potential financial loss. A misconfigured log_connections setting severely impacts security monitoring and incident response. Without connection logs, detecting suspicious activity, such as brute-force attacks or unauthorized access, becomes nearly impossible. Proactive threat hunting is significantly impaired. Enabling this setting provides invaluable audit trails for forensic analysis and compliance purposes. To mitigate this risk, ensure the log_connections flag is enabled for all Cloud SQL PostgreSQL instances. Regularly review the connection logs for anomalous activity. Implement security information and event management (SIEM) solutions to aggregate and analyze these logs for early threat detection.

## Remediation

Login to GCP Console Navigate to SQL Click on the PostgreSQL instance ID for which you want to enable the database flag from the list Click on 'Edit' NOTE: If the instance is stopped, You need to START the instance first to edit the configurations, then Click on EDIT. Go to the 'Flags' section under 'Customize your instance' To set a flag that has not been set on the instance before, click 'Add FLAG', choose the flag 'log_connections' from the drop-down menu and set the value as 'on'. If it is already set to 'off' for 'log_connections', from the drop-down menu set the value as 'on' Click on 'DONE' for the added/edited flag. Click on 'Save'
