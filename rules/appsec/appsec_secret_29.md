# CircleCI Personal Token detected in code
RuleID: APPSEC_SECRET_29
Sev: MEDIUM
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-29

## Impact

A CircleCI Personal Token grants full read and write permissions for API interaction with CI/CD services. Exposure of this token allows an attacker to execute unauthorized workflows, manipulate build processes, or access sensitive environment variables, leading to supply chain disruption or data exfiltration.

## How to Fix

[shared B0250]
