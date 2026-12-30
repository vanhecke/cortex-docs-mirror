# GCP PostgreSQL instance database flag log_parser_stats is not set to off misconfiguration detected i

ID: appsec/appsec2_gcp_15
Severity: Low
Tags: cortex-cloud, appsec

This rule is checking to verify if the 'log_parser_stats' flag in the PostgreSQL database is set to 'off'. This flag, when turned on, logs statistical information about query parsing and rewriting. While this might be useful for debugging, it can generate a vast amount of log data significantly consuming disk space, and may potentially lead to performance degradation. Therefore, for optimal performance and saving resources, it is generally recommended to set the 'log_parser_stats' flag to 'off' in a production environment.

## Response

Resource: google_sql_database_instance Arguments: settings.database_flags To fix the issue, you should ensure that the 'log_parser_stats' flag for your PostgreSQL database is set to 'off'. Here is an example of how to do it in your Terraform file: The above code is secure because the 'log_parser_stats' flag is explicitly set to 'off'. The 'log_parser_stats' flag in PostgreSQL enables detailed statistics for the parser stage of query execution, including the number of created and used tokens and the number of created and used parse nodes. Logging these statistics can have a significant performance impact. So, having this flag off helps in reducing the overhead of unnecessary logging, decreasing the chance of slowed performance of your PostgreSQL database. resource "google_sql_database_instance" "default" { name = "database" region = "us-central1" database_version = "POSTGRES_11" settings { database_flags { name = "log_parser_stats" value = "off" } } }
