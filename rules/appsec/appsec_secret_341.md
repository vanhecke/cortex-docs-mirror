# Snowflake Connector Credentials detected in code
RuleID: APPSEC_SECRET_341
Sev: LOW
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-341

## Impact

The Snowflake Connector Credential provides SQL access to the Snowflake Data Cloud. Exposure is an Extremely Critical Risk allowing an attacker to run SELECT * queries on massive data warehouses, leading to large-scale data exfiltration and regulatory breaches.

## How to Fix

[shared B0253]
