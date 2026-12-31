# Secrets found in logs of a GitLab CI pipeline
RuleID: APPSEC_CICD_256
Sev: MEDIUM
Cat: Credential Hygiene
Tags: cortex-cloud; appsec
src: ci-cd-security/credential-hygiene/appsec-cicd-256

## Impact

Secrets exposed in build log files can be used by an attacker who has taken over an account with system access to move laterally throughout the organization. Exposed secrets can be caused by not taking the appropriate safeguards to protect credentials or by printing credentials in a manner that bypasses the feature’s ability to detect credentials.
