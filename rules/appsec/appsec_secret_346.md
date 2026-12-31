# Langfuse Credentials detected in code
RuleID: APPSEC_SECRET_346
Sev: LOW
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-346

## Impact

The Langfuse Credential connects your app to LLM engineering observability. Exposure is a High Risk because these tools log full prompts and completions; an attacker could read sensitive user inputs sent to the AI that were logged for debugging purposes.

## How to Fix

[shared B0251]
