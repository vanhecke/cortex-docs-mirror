# Splunk User Credential detected in code
RuleID: APPSEC_SECRET_66
Sev: LOW
Cat: Database Credentials
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-66

## Impact

The Splunk User Credentials grant access to monitoring and logging data. Exposure allows unauthorized access to sensitive operational data and the possibility of altering system configurations and access levels.

## How to Fix

[shared B0247]
