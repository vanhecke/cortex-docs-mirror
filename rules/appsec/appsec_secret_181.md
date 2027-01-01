# Generic Terraform Variable Secret detected in code
RuleID: APPSEC_SECRET_181
Sev: MEDIUM
Cat: Environment Variables
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-181

## Impact

A Generic Terraform Variable Secret contains sensitive data (e.g., credentials, keys, PII) used to provision and configure cloud infrastructure. Exposure of this variable secret directly leaks the sensitive credential, granting an attacker unauthorized access to the provisioned cloud resources or the ability to modify the infrastructure state via code.

## How to Fix

[shared B0248]
