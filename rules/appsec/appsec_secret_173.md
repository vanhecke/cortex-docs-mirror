# Putty Private Key detected in code
RuleID: APPSEC_SECRET_173
Sev: HIGH
Cat: SSH Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-173

## Impact

The Putty Private Key is a cryptographic key used to securely authenticate with remote servers (SSH/Telnet). An attacker who obtains this key can impersonate the key owner and gain unauthorized access to remote servers and decrypt confidential communications.

## How to Fix

[shared B0250]
