# GCP PostgreSQL instance database flag log_min_error_statement is not set to Error or higher
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_SQL_DB_INSTANCE
Clouds: GCP
FID: 60000864
FType: GCP PostgreSQL instance database flag log_min_error_statement is not set to Error or higher
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-postgresql-instance-database-flag-log-min-error-statement-is-not-set-to-error-or-higher

## Description

PostgreSQL database instances lacking the 'log_min_error_statement' flag setting present a significant security risk. This misconfiguration prevents detailed logging of critical database errors, hindering incident response and forensic analysis. The 'log_min_error_statement' flag within Google Cloud Platform (GCP) PostgreSQL instances controls the minimum severity level logged for error statements, including the associated SQL statement. Without this flag properly configured, attacks like SQL injection attempts might go undetected, leaving the database vulnerable to exploitation and data breaches. A lack of detailed logs hampers effective security monitoring and incident investigation. The impact of this misconfiguration includes compromised data integrity and confidentiality, difficulty in tracing malicious activity, and reduced ability to comply with regulatory requirements. Setting 'log_min_error_statement' to at least 'WARNING' ensures that sufficient information is logged for security monitoring and incident response. This provides valuable insights for troubleshooting and forensic analysis. To mitigate this risk, ensure the 'log_min_error_statement' flag is set to an appropriate severity level (e.g., 'WARNING' or 'ERROR') for all GCP PostgreSQL instances. Regularly review and update the logging policy to reflect evolving security needs and ensure that logs are appropriately monitored and archived. Implement a mechanism to monitor the flag's configuration and alert on any changes or unset values.

## Remediation

Manual steps: Google Cloud SQL DB Instance - Manual remediation steps: Log in to the GCP console Navigate SQL Instances page Click on the reported PostgreSQL instance Click 'EDIT' NOTE: If the instance is stopped, you need to START the instance first to edit the configurations, then click on 'EDIT'. Under the 'Flags and parameters' section, click on 'ADD A DATABASE FLAG'. Choose the flag 'log_min_error_statement' from the drop-down menu and set the value any of these values :error,log,fatal, and panic. Click 'Save'
