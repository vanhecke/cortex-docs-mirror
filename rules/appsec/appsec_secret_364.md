# OpenRouter API Key detected in code
RuleID: APPSEC_SECRET_364
Sev: LOW
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-364

## Impact

The OpenRouter API Key grants access to an aggregator of various LLMs (Claude, GPT, PaLM).\nExposure is a High Risk allowing an attacker to route massive prompt volumes through the router, exhausting prepaid credits across multiple underlying providers simultaneously.

## How to Fix

[shared B0247]
