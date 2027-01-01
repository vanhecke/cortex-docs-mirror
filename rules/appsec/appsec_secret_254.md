# Zapier webhook url detected in code
RuleID: APPSEC_SECRET_254
Sev: MEDIUM
Cat: Third-Party Services
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-254

## Impact

A Zapier Webhook URL allows external services to trigger actions in your integrations. Exposure allows unauthorized individuals to trigger actions in your Zapier integrations, causing unintended consequences or data manipulation.

## How to Fix

[shared B0247]
