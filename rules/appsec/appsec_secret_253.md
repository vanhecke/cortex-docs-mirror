# LaunchDarkly SDK key detected in code
RuleID: APPSEC_SECRET_253
Sev: MEDIUM
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-253

## Impact

The LaunchDarkly SDK Key is a confidential access key used to authenticate with the feature flagging service. Compromise of this key could allow an attacker to unauthorizedly access, modify, or disrupt feature flag configurations, potentially causing service instability or exposing critical business logic.

## How to Fix

[shared B0247]
