# GCP PostgreSQL instance database flag log_disconnections is disabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_SQL_DB_INSTANCE
Clouds: GCP
FID: 60000414
FType: GCP PostgreSQL instance database flag log_disconnections is disabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-postgresql-instance-database-flag-log-disconnections-is-disabled

## Description

Disabling the log_disconnections flag on Google Cloud Platform (GCP) PostgreSQL instances presents a security risk by hindering the detection of unauthorized database access and unusual activity. The log_disconnections flag in PostgreSQL controls logging of database session terminations. Disabling it prevents recording connection closures, making it difficult to identify suspicious login attempts, brute-force attacks, or compromised accounts. Attackers could exploit this lack of logging to maintain persistent access without detection. A misconfiguration resulting in disabled log_disconnections compromises incident response capabilities. Without logs detailing session terminations, identifying the source and extent of a data breach or unauthorized access becomes significantly more challenging, increasing the time to remediation and potential data loss. Enabling this flag provides valuable audit trails for security monitoring and forensic analysis. To mitigate this risk, enable the log_disconnections flag on all GCP PostgreSQL instances. Regularly review the logs for unusual activity, such as frequent disconnections from untrusted IP addresses or failed login attempts. Implement centralized log management for easier monitoring and analysis across all database instances.

## Remediation

Login to GCP Console Navigate to SQL Click on the PostgreSQL instance ID for which you want to enable the database flag from the list Click 'Edit' NOTE: If the instance is stopped, You need to START instance first to edit the configurations, then Click on EDIT. Go to the 'Flags' section under 'Configuration options' To set a flag that has not been set on the instance before, click 'Add item', choose the flag 'log_disconnections' from the drop-down menu and set the value as 'on'. If it is already set to 'off' for 'log_disconnections', from the drop-down menu set the value as 'on' Click on 'Save'
