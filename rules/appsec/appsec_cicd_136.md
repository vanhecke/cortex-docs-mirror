# GitLab CI environment variables exposed when printed to log
RuleID: APPSEC_CICD_136
Sev: LOW
Cat: Credential Hygiene
Tags: cortex-cloud; appsec
src: ci-cd-security/credential-hygiene/appsec-cicd-136

## Impact

Environment variables are widely used in CI/CD systems as a common method of sharing secrets between processes. They may contain credentials, internal host addresses, and additional sensitive information. Once environment variables are printed to the pipeline job log, an attacker with access to the log can exfiltrate these secrets, reaching sensitive resources.
