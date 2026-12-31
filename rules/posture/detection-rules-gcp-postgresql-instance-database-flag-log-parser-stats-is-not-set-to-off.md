# GCP PostgreSQL instance database flag log_parser_stats is not set to off
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_SQL_DB_INSTANCE
Clouds: GCP
FID: 60000588
FType: GCP PostgreSQL instance database flag log_parser_stats is not set to off
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-postgresql-instance-database-flag-log-parser-stats-is-not-set-to-off

## Description

PostgreSQL database instances with the log_parser_stats flag not set to 'off' represent a potential security risk. The flag enables detailed logging of query parser performance, unnecessarily increasing log volume and potentially impacting database performance. The log_parser_stats flag, within the PostgreSQL database instance configuration, controls the logging of parser performance statistics. Leaving this flag enabled generates excessive log data, creating a potential for log management issues and impacting database performance. An attacker could exploit this by overwhelming the system with log data, potentially causing denial-of-service conditions or masking malicious activity within the increased log noise. A misconfiguration resulting in excessive logging can lead to storage exhaustion, impacting database availability and performance. Disabling log_parser_stats reduces unnecessary logging, improving system performance and reducing the potential attack surface by minimizing the volume of data an attacker could exploit. This best practice enhances security posture by reducing log management overhead and improving overall database efficiency. To mitigate this risk, ensure the log_parser_stats flag is set to 'off' for all PostgreSQL database instances. Regularly review and audit database configurations to maintain this setting. Implement monitoring to alert on unexpected increases in log volume, which could indicate a misconfiguration or malicious activity.

## Remediation

Log in to GCP console Navigate SQL Instances page Click on reported PostgreSQL instance Click EDIT If the flag has not been set on the instance, Under 'Customize your instance', click on 'ADD FLAG' in 'Flags' section, choose the flag 'log_parser_stats' from the drop-down menu and set the value as 'off' OR If the flag has been set to other than off, Under 'Customize your instance', In 'Flags' section choose the flag 'log_parser_stats' and set the value as 'off' Click on 'DONE' and then 'SAVE'
