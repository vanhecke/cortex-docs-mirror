# Elastic Cloud Credentials detected in code
RuleID: APPSEC_SECRET_123
Sev: MEDIUM
Cat: Database Credentials
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-123

## Impact

Elastic Cloud Credentials (API keys or passwords) authenticate access to your hosted Elasticsearch clusters and Kibana instances. Compromise of these credentials grants an attacker unauthorized access to your deployment configurations, allowing them to read sensitive security logs, exfiltrate application data, or potentially disrupt the core clusters.

## How to Fix

[shared B0252]
