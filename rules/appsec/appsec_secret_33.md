# Databricks Authentication Token detected in code
RuleID: APPSEC_SECRET_33
Sev: LOW
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-33

## Impact

A Databricks Authentication Token (PAT) provides access to Databricks REST APIs for data analytics services. Exposure grants an attacker unauthorized access to analytics data, misuse of data processing capabilities, and potential ability to exfiltrate sensitive business data.

## How to Fix

[shared B0252]
