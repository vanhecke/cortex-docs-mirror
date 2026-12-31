# GCP PostgreSQL instance with log_checkpoints database flag is disabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_SQL_DB_INSTANCE
Clouds: GCP
FID: 60000415
FType: GCP PostgreSQL instance with log_checkpoints database flag is disabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-postgresql-instance-with-log-checkpoints-database-flag-is-disabled

## Description

Disabling the log_checkpoints flag on Google Cloud Platform (GCP) PostgreSQL instances poses a significant security risk by hindering the ability to track and analyze database activity. This prevents effective monitoring and troubleshooting, potentially masking malicious actions. The log_checkpoints flag within the PostgreSQL database configuration controls the logging of checkpoint and restart point information. Disabling this setting prevents the recording of crucial database events, making it difficult to reconstruct the database's state during failures or security incidents. Attackers could exploit this lack of logging to cover their tracks, making incident response and forensic analysis significantly more challenging. Without proper checkpoint logging, identifying and recovering from data corruption or unauthorized modifications becomes substantially more complex. Comprehensive logging is crucial for auditing, compliance, and ensuring the integrity and availability of the database. Maintaining complete logs allows for faster identification and remediation of security issues and facilitates effective disaster recovery. To mitigate this misconfiguration, ensure the log_checkpoints flag is enabled on all GCP PostgreSQL instances. Regularly review database logs for suspicious activity. Implement robust monitoring and alerting to detect unusual database behavior. Consider implementing a centralized logging solution for easier analysis and management of logs across multiple instances.

## Remediation

Login to GCP Console Navigate to SQL Select the PostgreSQL instance for which you want to enable the database flag from the list Click 'Edit' NOTE: If the instance is stopped, You need to START instance first to edit the configurations, then Click on EDIT. Go to the 'Flags' section under 'Configuration options' Click 'Add item', choose the flag 'log_checkpoints' from the drop-down menu and set the value to 'on' OR If 'log_checkpoints' database flag is already set to 'off', from the drop-down menu set the value to 'on' Click on 'Save'
