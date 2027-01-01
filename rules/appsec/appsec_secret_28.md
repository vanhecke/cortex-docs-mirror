# Buildkite Agent Token detected in code
RuleID: APPSEC_SECRET_28
Sev: LOW
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-28

## Impact

The Buildkite Agent Token is required for an agent to connect to the Buildkite service and receive work. Exposure allows an attacker to register a rogue agent or perform unauthorized actions, potentially leading to unauthorized execution of arbitrary code within your build environment and supply chain compromise.

## How to Fix

[shared B0246]
