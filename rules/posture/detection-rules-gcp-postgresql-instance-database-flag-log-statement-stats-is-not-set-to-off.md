# GCP PostgreSQL instance database flag log_statement_stats is not set to off
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_SQL_DB_INSTANCE
Clouds: GCP
FID: 60000585
FType: GCP PostgreSQL instance database flag log_statement_stats is not set to off
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-postgresql-instance-database-flag-log-statement-stats-is-not-set-to-off

## Description

PostgreSQL database instances with the log_statement_stats flag enabled pose a security risk due to excessive logging and potential performance degradation. The log_statement_stats flag in Google Cloud Platform (GCP) PostgreSQL instances enables detailed query performance logging. While helpful for troubleshooting, excessive logging can consume significant disk space, impacting performance and potentially leading to denial-of-service conditions. Untrusted actors could exploit this misconfiguration to gain insights into database activity and potentially identify vulnerabilities for further attacks. Uncontrolled logging increases storage costs and can lead to performance issues, hindering database availability and impacting application functionality. Disabling this flag minimizes logging overhead, improving database performance and reducing the risk of attackers exploiting excessive log data. To mitigate this risk, ensure the log_statement_stats flag is set to 'off' for all GCP PostgreSQL instances. Regularly review database configurations and enforce this setting through infrastructure-as-code or automated security checks. Implement monitoring to detect any unintended changes to this setting.

## Remediation

Log in to GCP console Navigate SQL Instances page Click on reported PostgreSQL instance Click EDIT If the flag has not been set on the instance, Under 'Customize your instance', click on 'ADD FLAG' in 'Flags' section, choose the flag 'log_statement_stats' from the drop-down menu and set the value as 'off' OR If the flag has been set to other than off, Under 'Customize your instance', In 'Flags' section choose the flag 'log_statement_stats' and set the value as 'off' Click on 'DONE' and then 'SAVE'
