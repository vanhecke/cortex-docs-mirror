# Okta Keys Client Secret detected in code
RuleID: APPSEC_SECRET_180
Sev: HIGH
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-180

## Impact

The Okta Client Secret is critical for authenticating applications in OAuth/OIDC flows. Exposing this secret is a Critical Risk, allowing malicious actors to exploit authentication mechanisms and potentially compromise sensitive identity data and services integrated with Okta.

## How to Fix

[shared B0250]
