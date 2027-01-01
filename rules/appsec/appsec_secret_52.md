# LaunchDarkly Personal Token detected in code
RuleID: APPSEC_SECRET_52
Sev: LOW
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-52

## Impact

The LaunchDarkly Personal Token grants programmatic access to feature flag configurations. Exposure could lead to feature flag manipulation, resulting in inadvertent application behavior changes, service instability, or premature exposure of critical functionality.

## How to Fix

[shared B0247]
