# GCP PostgreSQL instance database flag log_min_duration_statement is not set to -1
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_SQL_DB_INSTANCE
Clouds: GCP
FID: 60000428
FType: GCP PostgreSQL instance database flag log_min_duration_statement is not set to -1
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-postgresql-instance-database-flag-log-min-duration-statement-is-not-set-to-1

## Description

Cloud SQL PostgreSQL instances with log_min_duration_statement not set to -1 are vulnerable to data exposure. The log_min_duration_statement flag in Google Cloud SQL's PostgreSQL configuration controls the minimum execution time (in milliseconds) for statements to be logged. Leaving this flag unset or set to a value other than -1 enables query logging, potentially exposing sensitive data like credentials or business logic within query details. Attackers could leverage this exposed information to further compromise the database. Failure to disable statement logging through proper configuration of log_min_duration_statement exposes sensitive data within database logs. This significantly increases the risk of data breaches, impacting privacy regulations compliance and potentially leading to financial loss and reputational damage. Setting the flag to -1 ensures no query details are logged, minimizing the attack surface. To mitigate this misconfiguration, set the log_min_duration_statement flag to -1 for all Cloud SQL PostgreSQL instances.

## Remediation

Log in to GCP console Navigate SQL Instances page Click on reported PostgreSQL instance Click EDIT NOTE: If the instance is stopped, You need to START instance first to edit the configurations, then Click on EDIT. If the flag has not been set on the instance, Under 'Configuration options', click on 'Add item' in 'Flags' section, choose the flag 'log_min_duration_statement' from the drop-down menu and set the value as '-1' OR If the flag has been set to other than -1, Under 'Configuration options', In 'Flags' section choose the flag 'log_min_duration_statement' and set the value as '-1' Click Save
