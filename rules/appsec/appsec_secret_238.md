# Azure OpenAI API key detected in code
RuleID: APPSEC_SECRET_238
Sev: MEDIUM
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-238

## Impact

The Azure OpenAI API Key is the confidential credential used to authenticate requests to your proprietary AI model capabilities. Exposure of this key is a Critical Risk, granting an attacker the "front door" to the service, enabling billing fraud, resource consumption abuse, and potential access to enterprise data pipelines and model outputs.

## How to Fix

[shared B0248]
