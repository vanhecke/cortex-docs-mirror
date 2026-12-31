# NX Cloud token detected in code
RuleID: APPSEC_SECRET_241
Sev: HIGH
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-241

## Impact

The NX Cloud token (read-write) grants access to the remote cache. Exposure risks cache poisoning by uploading modified output files, allowing attackers to run arbitrary code on developer machines or CI systems.

## How to Fix

[shared B0251]
