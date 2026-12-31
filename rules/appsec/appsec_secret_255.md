# GitLab enterprise server key detected in code
RuleID: APPSEC_SECRET_255
Sev: MEDIUM
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-255

## Impact

A GitLab Enterprise Server Key is a Personal Access Token (PAT) used to authenticate with a self-managed server API. A leaked token allows an attacker to gain unauthorized access to the account, compromise proprietary code, modify repositories, or inject malicious code, posing a critical threat to the software supply chain.

## How to Fix

[shared B0250]
