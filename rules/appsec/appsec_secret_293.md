# Azure API Management Repository Key detected in code
RuleID: APPSEC_SECRET_293
Sev: MEDIUM
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-293

## Impact

The Azure API Management Repository Key is a highly sensitive key for internal repository access within APIM (tied to configuration). Exposure grants an attacker isolated administrative access to the APIM management plane, risking unauthorized configuration changes, manipulation of traffic policies, or bypassing security enforcements.

## How to Fix

[shared B0252]
