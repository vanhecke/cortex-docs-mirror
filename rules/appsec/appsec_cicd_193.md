# Environment variables exposed when printed to log in Azure Pipelines

ID: appsec/appsec_cicd_193
Severity: Low
Tags: cortex-cloud, appsec

Environment variables are widely used in CI/CD systems as a common method of sharing secrets between processes. They may contain credentials, internal host addresses, and additional sensitive information. Once environment variables are printed to the pipeline job log, an attacker with access to the log can exfiltrate these secrets, reaching sensitive resources.
