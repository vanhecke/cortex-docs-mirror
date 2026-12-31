# GCP PostgreSQL instance database flag log_planner_stats is not set to off
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_SQL_DB_INSTANCE
Clouds: GCP
FID: 60000587
FType: GCP PostgreSQL instance database flag log_planner_stats is not set to off
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-postgresql-instance-database-flag-log-planner-stats-is-not-set-to-off

## Description

PostgreSQL instances with the log_planner_stats flag not set to 'off' present a security risk. The flag, when enabled, generates detailed planner statistics within PostgreSQL logs for every query. The log_planner_stats flag resides within the PostgreSQL database instance configuration. Leaving it enabled unnecessarily increases log volume, potentially impacting performance and storage consumption. Excessive logging can overwhelm monitoring systems, hindering threat detection. Furthermore, detailed query plans exposed in logs could reveal sensitive information about database schema and application logic, aiding attackers in crafting targeted exploits. Unnecessary logging leads to increased operational costs due to higher storage and processing requirements. It also introduces a risk of data leakage and compromised database security if sensitive information within query plans is accessed by unauthorized entities. Setting log_planner_stats to 'off' minimizes this risk while maintaining essential logging for troubleshooting purposes. To mitigate this misconfiguration, explicitly set the log_planner_stats flag to 'off' for all PostgreSQL instances. Regularly review and audit database configurations to ensure this setting remains in place. Implement robust logging and monitoring solutions that effectively manage log volumes, while alerting on anomalous activity.

## Remediation

Log in to GCP console Navigate SQL Instances page Click on reported PostgreSQL instance Click EDIT If the flag has not been set on the instance, Under 'Customize your instance', click on 'ADD FLAG' in 'Flags' section, choose the flag 'log_planner_stats' from the drop-down menu and set the value as 'off' OR If the flag has been set to other than off, Under 'Customize your instance', In 'Flags' section choose the flag 'log_planner_stats' and set the value as 'off' Click on 'DONE' and then 'SAVE'
