# Azure Entra ID Token detected in code
RuleID: APPSEC_SECRET_300
Sev: MEDIUM
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-300

## Impact

The Azure Entra ID Token (OAuth or Actor token) is an identity credential for the entire Microsoft 365/Azure tenant. Compromise is an Extremely Critical Risk that can bypass MFA, Conditional Access, and logging, allowing an attacker to impersonate any user (including Global Administrators) across the entire tenant, leading to a massive infrastructure takeover.

## How to Fix

[shared B0250]
