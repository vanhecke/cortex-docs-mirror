# Azure DevOps Personal Access Token with Organization detected in code
RuleID: APPSEC_SECRET_349
Sev: LOW
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-349

## Impact

The Azure DevOps Personal Access Token (PAT) allows access to the Microsoft dev ecosystem. Exposure is a Critical Risk allowing an attacker to bypass SSO, access Repos and Boards, and potentially modify Release pipelines to deploy compromised code to Azure resources.

## How to Fix

[shared B0250]
