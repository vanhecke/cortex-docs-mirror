# GCP PostgreSQL instance database flag log_temp_files is not set to 0
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_SQL_DB_INSTANCE
Clouds: GCP
FID: 60000424
FType: GCP PostgreSQL instance database flag log_temp_files is not set to 0
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-postgresql-instance-database-flag-log-temp-files-is-not-set-to-0

## Description

PostgreSQL instances with the 'log_temp_files' flag not set to 0 represent a potential security misconfiguration. The 'log_temp_files' flag in Google Cloud Platform (GCP) PostgreSQL instances controls the logging of temporary file information. Setting it to 0 logs all temporary files, while other values log only files exceeding a size threshold. Failure to log all temporary files hinders the detection of performance issues, potentially masking resource starvation attacks or inefficient application code. Attackers could exploit this to consume resources unnoticed, impacting service availability or performance. The impact of this misconfiguration is reduced visibility into resource usage, making it difficult to detect malicious activity or performance bottlenecks. Logging all temporary file information provides comprehensive monitoring, aiding in the identification of suspicious activity and performance optimization. Proactive monitoring is crucial for maintaining system stability and security. To mitigate this, ensure the 'log_temp_files' flag is set to 0 for all GCP PostgreSQL instances. Regularly review instance configurations and implement monitoring alerts that trigger on changes to this setting. This proactive approach ensures comprehensive logging and early detection of potential issues.

## Remediation

Log in to GCP console Navigate SQL Instances page Click on reported PostgreSQL instance Click EDIT NOTE: If the instance is stopped, You need to START instance first to edit the configurations, then Click on EDIT. If the flag has not been set on the instance, Under 'Configuration options', click on 'Add item' in 'Flags' section, choose the flag 'log_temp_files' from the drop-down menu and set the value as '0' OR If the flag has been set to other than 0, Under 'Configuration options', In 'Flags' section choose the flag 'log_temp_files' and set the value as '0' Click Save
