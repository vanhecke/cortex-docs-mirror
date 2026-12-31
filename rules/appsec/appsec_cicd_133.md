# Secrets found in console output of a GitHub Actions pipeline
RuleID: APPSEC_CICD_133
Sev: MEDIUM
Cat: Credential Hygiene
Tags: cortex-cloud; appsec
src: ci-cd-security/credential-hygiene/appsec-cicd-133

## Impact

Secrets exposed in build log files can be used by an attacker that has taken over an account with access to the system in order to move laterally in the organization. Exposed secrets can be caused by not using the relevant feature to protect credentials or by printing credentials in a way that bypasses the feature's ability to detect credentials.
