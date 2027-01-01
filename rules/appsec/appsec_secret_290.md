# Anthropic Admin Key detected in code
RuleID: APPSEC_SECRET_290
Sev: HIGH
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-290

## Impact

The Anthropic Admin Key is a highly privileged API key for the Claude API. Exposure is an Extremely Critical Risk, allowing malicious actors to incur massive charges (billing fraud) and potentially have broader administrative privileges over the AI service.

## How to Fix

[shared B0247]
