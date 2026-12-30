# Environment variables exposed when printed to log

ID: appsec/appsec_cicd_134
Severity: Low
Tags: cortex-cloud, appsec

Environment variables are widely used in CI/CD systems as a common method of sharing secrets between processes. They may contain credentials, internal host addresses, and additional sensitive information. Once environment variables are printed to the pipeline job log, an attacker with access to the log can exfiltrate these secrets, reaching sensitive resources.

## Response

Avoid running the env or printenv commands in the pipeline, which print the values of all environment variables including secrets, to the pipeline job logs. Instead, print only required variables, verifying that no sensitive information is included.
