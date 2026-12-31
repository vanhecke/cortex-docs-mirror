# Groq API Key detected in code
RuleID: APPSEC_SECRET_320
Sev: HIGH
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-320

## Impact

The Groq API Key grants access to the Groq LPU (Language Processing Unit) inference engine. Exposure is a High Risk allowing an attacker to hijack ultra-low latency compute resources for their own AI workloads, rapidly depleting budget quotas intended for real-time production applications.

## How to Fix

[shared B0251]
