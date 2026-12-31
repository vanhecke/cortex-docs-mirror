# Elastic Email Key detected in code
RuleID: APPSEC_SECRET_40
Sev: LOW
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-40

## Impact

The Elastic Email Key grants programmatic control over email sending services. Exposure is a Critical Risk allowing an attacker to send massive volumes of unauthorized spam, phishing, or spoofing emails using your domain reputation, resulting in reputational damage and potential service blacklisting.

## How to Fix

[shared B0251]
