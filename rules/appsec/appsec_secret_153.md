# Azure Active Directory Client Secret detected in code
RuleID: APPSEC_SECRET_153
Sev: HIGH
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-153

## Impact

The Azure Active Directory (AAD) Client Secret (now Microsoft Entra ID) is used by an application to prove its identity and request access tokens. Exposure grants an attacker the ability to impersonate the application identity, inheriting all of its delegated permissions. This is a Critical Compromise that can lead to unauthorized resource access and potential full account takeover within the organization.

## How to Fix

[shared B0252]
