# NuGet API Key detected in code
RuleID: APPSEC_SECRET_99
Sev: MEDIUM
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-99

## Impact

A NuGet API Key is a token used for publishing packages and managing the NuGet gallery. Compromise enables an attacker to perform unauthorized package management operations, including injecting malicious payloads into packages consumed by the .NET ecosystem.

## How to Fix

[shared B0246]
