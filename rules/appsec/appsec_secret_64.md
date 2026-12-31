# RubyGems API Key detected in code
RuleID: APPSEC_SECRET_64
Sev: LOW
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-64

## Impact

The RubyGems API Key is used for package management, including publishing and deleting Ruby libraries. Exposure of this key creates a critical supply chain vulnerability, enabling an attacker to tamper with published packages and distribute malicious code to consumers.

## How to Fix

[shared B0250]
