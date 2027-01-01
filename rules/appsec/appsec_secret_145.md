# AWS SES client secret detected in code
RuleID: APPSEC_SECRET_145
Sev: LOW
Cat: Cloud Service Provider Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-145

## Impact

The AWS Simple Email Service (SES) client secret grants programmatic access to send emails using your verified domains. Compromise of this credential allows an attacker to abuse your authorized email reputation, enabling large-scale spam, phishing, or spoofing attacks, leading to irreparable reputational damage and high, unauthorized usage charges.

## How to Fix

[shared B0248]
