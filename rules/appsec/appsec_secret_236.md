# Snowflake credentials detected in code
RuleID: APPSEC_SECRET_236
Sev: HIGH
Cat: Database Credentials
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-236

## Impact

Snowflake Credentials grant Critical Risk access to the data warehouse. Exposure gives unauthorized users access to sensitive data stored in the warehouse, resulting in data breaches, financial loss, and compromise of data integrity.

## How to Fix

[shared B0253]
