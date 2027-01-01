# Rails Master Key detected in code
RuleID: APPSEC_SECRET_256
Sev: MEDIUM
Cat: Encryption Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-256

## Impact

The Rails Master Key is a highly sensitive credential used for encrypting sensitive data, such as database credentials and session cookies. Exposure of this key could allow attackers to decrypt sensitive information, hijack user sessions, or gain unauthorized access to the application’s underlying data.

## How to Fix

[shared B0250]
