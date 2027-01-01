# Redshift credentials detected in code
RuleID: APPSEC_SECRET_243
Sev: HIGH
Cat: Database Credentials
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-243

## Impact

Redshift Credentials grant Critical Risk access to the data warehouse cluster. Exposure allows the attacker to execute queries, potentially leading to the theft or manipulation of large, sensitive datasets.

## How to Fix

[shared B0249]
