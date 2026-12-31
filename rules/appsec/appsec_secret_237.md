# Azure OpenAI API endpoint detected in code
RuleID: APPSEC_SECRET_237
Sev: LOW
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-237

## Impact

The Azure OpenAI API endpoint is the target URL for your dedicated large language model service. While the endpoint alone is low risk, its exposure alongside an API key is a Critical Risk vector, enabling an attacker to target the service instance, consume high-cost quotas, or potentially access sensitive data flowing through the AI service.

## How to Fix

[shared B0252]
