# Secrets found in console output of a GitHub Actions pipeline

ID: appsec/appsec_cicd_133
Severity: Medium
Tags: cortex-cloud, appsec

Secrets exposed in build log files can be used by an attacker that has taken over an account with access to the system in order to move laterally in the organization. Exposed secrets can be caused by not using the relevant feature to protect credentials or by printing credentials in a way that bypasses the feature's ability to detect credentials.
