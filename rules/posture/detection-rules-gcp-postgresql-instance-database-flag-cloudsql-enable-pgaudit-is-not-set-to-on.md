# GCP PostgreSQL instance database flag cloudsql.enable_pgaudit is not set to on

ID: posture/detection-rules-gcp-postgresql-instance-database-flag-cloudsql-enable-pgaudit-is-not-set-to-on
Severity: Low
Type: Detection
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

GCP PostgreSQL database instances lacking the cloudsql.enable_pgaudit flag enabled represent a significant security misconfiguration. The cloudsql.enable_pgaudit flag in Google Cloud SQL enables the pgAudit extension, providing detailed auditing of database activity. Disabling this flag leaves database operations unmonitored, increasing the risk of unauthorized access, data breaches, and malicious activity going undetected. Attackers could exploit this lack of logging to compromise the database without leaving a traceable audit trail. The impact of this misconfiguration is a complete absence of auditing for database actions. This hinders incident response, compliance efforts, and the ability to detect and respond to security breaches effectively. Enabling cloudsql.enable_pgaudit ensures detailed logging of all database events, providing crucial information for security monitoring, forensic analysis, and compliance audits. To mitigate this, ensure the cloudsql.enable_pgaudit flag is set to on for all PostgreSQL instances. Regularly review database configurations to maintain this setting and ensure the pgAudit extension is properly installed and functioning. Implement centralized logging and monitoring to facilitate prompt detection of any suspicious database activity.

## Response

It is recommended to set the 'cloudsql.enable_pgaudit' flag to 'on' for PostgreSQL database. To update the flag of GCP PostgreSQL instance, please refer to the URL given below and set cloudsql.enable_pgaudit flag to on: https://cloud.google.com/sql/docs/postgres/flags#set_a_database_flag
