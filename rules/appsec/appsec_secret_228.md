# Base64 AWS SES keys detected in code
RuleID: APPSEC_SECRET_228
Sev: LOW
Cat: Cloud Service Provider Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-228

## Impact

A Base64 encoded AWS SES Key provides programmatic access to send emails using your verified domains. Exposure allows an attacker to abuse your authorized email reputation, enabling large-scale spam, phishing, or spoofing attacks from your domain, resulting in significant brand damage and potential service blacklisting. (The Base64 encoding offers no security benefit and is treated as plaintext exposure).

## How to Fix

[shared B0248]
