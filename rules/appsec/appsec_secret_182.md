# SMTP credentials Password detected in code
RuleID: APPSEC_SECRET_182
Sev: MEDIUM
Cat: Database Credentials
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-182

## Impact

The SMTP credentials Password grants authentication to the email server. Exposure allows an attacker to impersonate the organization to send emails, leading to widespread phishing, domain blacklisting, and severe reputation damage.

## How to Fix

[shared B0249]
