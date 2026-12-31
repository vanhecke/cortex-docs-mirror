# GCP PostgreSQL instance database flag log_error_verbosity is not set to default or stricter
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_SQL_DB_INSTANCE
Clouds: GCP
FID: 60000584
FType: GCP PostgreSQL instance database flag log_error_verbosity is not set to default or stricter
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-postgresql-instance-database-flag-log-error-verbosity-is-not-set-to-default-or-stricter

## Description

PostgreSQL database instances with log_error_verbosity not set to 'DEFAULT' or 'TERSE' exhibit a misconfiguration that reduces the detail level of error logging. The log_error_verbosity flag in GCP PostgreSQL instances controls the verbosity of error logs. Setting it to 'VERBOSE' generates excessive logs, while 'TERSE' or 'DEFAULT' provide a balance between detail and manageability. Insufficient logging detail hinders effective security monitoring, making it difficult to detect and respond to attacks or misconfigurations promptly, potentially leading to data breaches or service disruptions. A misconfigured log_error_verbosity setting hampers incident response and security analysis. Comprehensive logging is crucial for identifying and remediating security incidents, such as unauthorized access attempts or data exfiltration. Maintaining adequate logging detail enables faster threat detection and reduces the impact of security breaches. To mitigate this misconfiguration, ensure all GCP PostgreSQL instances have their log_error_verbosity flag set to either 'DEFAULT' or 'TERSE'.

## Remediation

Log in to GCP console Navigate SQL Instances page Click on reported PostgreSQL instance Click EDIT If the flag has not been set on the instance, Under 'Customize your instance', click on 'ADD FLAG' in 'Flags' section, choose the flag 'log_error_verbosity' from the drop-down menu and set the value as 'default' or 'terse' OR If the flag has been set to other than default or terse, Under 'Customize your instance', In 'Flags' section choose the flag 'log_error_verbosity' and set the value as 'default' or 'terse' Click on 'DONE' and then 'SAVE'
