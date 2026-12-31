# GCP PostgreSQL instance database flag log_executor_stats is not set to off
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_SQL_DB_INSTANCE
Clouds: GCP
FID: 60000586
FType: GCP PostgreSQL instance database flag log_executor_stats is not set to off
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-postgresql-instance-database-flag-log-executor-stats-is-not-set-to-off

## Description

PostgreSQL database instances with the log_executor_stats flag set to anything other than 'off' present a significant security risk. Leaving this flag enabled generates excessive log files, potentially consuming significant storage resources and impacting database performance. The log_executor_stats flag in Google Cloud Platform (GCP) PostgreSQL instances controls the logging of executor performance statistics. Enabling this flag, while useful for troubleshooting, generates verbose logs. Excessive logging can lead to storage exhaustion, impacting application performance and potentially causing denial-of-service conditions. Untrusted actors might exploit this increased log volume to infer sensitive information from the logs. A misconfiguration allowing log_executor_stats to remain on results in performance degradation and increased storage costs. Furthermore, the detailed logging could expose sensitive information within the query plans, potentially revealing database schema details or application logic. Setting the flag to 'off' minimizes the risk of data exposure and performance bottlenecks. To mitigate this, ensure the log_executor_stats flag is explicitly set to 'off' for all PostgreSQL instances. Regularly audit the configuration of all database instances to confirm that this setting remains correctly implemented. Implement automated monitoring and alerting to detect any changes to this setting.

## Remediation

Log in to the GCP console Navigate SQL Instances page Click on reported PostgreSQL instance Click EDIT If the flag has not been set on the instance, Under 'Customize your instance', click on 'ADD FLAG' in the 'Flags' section, choose the flag 'log_executor_stats' from the drop-down menu, and set the value as 'off' OR If the flag has been set to other than off, Under 'Customize your instance', In 'Flags' section choose the flag 'log_executor_stats' and set the value as 'off' Click on 'DONE' and then 'SAVE'
