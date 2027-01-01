# GitHub App Keys detected in code
RuleID: APPSEC_SECRET_235
Sev: MEDIUM
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-235

## Impact

GitHub App Keys are sensitive developer or build credentials (such as a Personal Access Token or an app’s Client ID/Secret) used to authenticate CI runners or publishing pipelines. Exposure allows attackers to impersonate a developer or automation system, leading to a critical supply chain attack.

## How to Fix

[shared B0246]
