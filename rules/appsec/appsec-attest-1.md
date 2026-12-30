# Artifact signing operation failure detected in pipeline

ID: appsec/appsec-attest-1
Severity: Critical
Tags: cortex-cloud, appsec

The cortex-cli attest sign command failed during a CI/CD pipeline run (e.g. key unavailable, token rejected, registry push permission denied). The build artifact was NOT signed.
