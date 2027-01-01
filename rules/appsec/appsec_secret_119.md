# Databricks Authentication Token With Hostname detected in code
RuleID: APPSEC_SECRET_119
Sev: HIGH
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-119

## Impact

A Databricks Authentication Token (PAT) grants scoped access to a Databricks workspace for data analytics and processing. Exposure of this token provides an attacker with unauthorized access to your Databricks environment, potentially resulting in data exfiltration from Delta Lakes, unauthorized computational resource usage, or manipulation of critical data pipelines.

## How to Fix

[shared B0248]
