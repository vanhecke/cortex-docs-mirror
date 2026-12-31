# Workato API key detected in code
RuleID: APPSEC_SECRET_249
Sev: MEDIUM
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-249

## Impact

The Workato API Key grants access to manage recipes, connections, and jobs. Exposure allows an attacker to deploy malicious recipe manifests, compromise on-prem agents, or exfiltrate data managed by connected systems.

## How to Fix

[shared B0251]
