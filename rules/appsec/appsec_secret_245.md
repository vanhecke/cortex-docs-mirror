# Solr credentials detected in code
RuleID: APPSEC_SECRET_245
Sev: LOW
Cat: Database Credentials
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-245

## Impact

Solr Credentials grant authenticated access to the search platform instance. Exposure allows an attacker to perform unauthorized actions, which has historically led to Authentication bypass and potential Remote Code Execution (RCE).

## How to Fix

[shared B0249]
