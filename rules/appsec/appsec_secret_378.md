# Anthropic API Key detected in code
RuleID: APPSEC_SECRET_378
Sev: CRITICAL
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-378

## Impact

Anthropic API keys provide access to Claude AI models and services. Exposed keys could allow attackers to consume your API quota, access conversation history, or use the service for malicious purposes at your expense. This could result in significant financial costs and potential data exposure. Rotate immediately.

## How to Fix

Rotate the Anthropic API key immediately. Review API usage logs for unauthorized activity. Implement rate limiting and usage monitoring to detect anomalies.
