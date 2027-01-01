# Dify API Key was detected in code
RuleID: APPSEC_SECRET_330
Sev: HIGH
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-330

## Impact

The Dify API Key authenticates to the Dify LLM application platform. Exposure is a High Risk allowing an attacker to access the specific knowledge bases (RAG) connected to the app, effectively leaking the proprietary documents uploaded for AI context.

## How to Fix

[shared B0247]
