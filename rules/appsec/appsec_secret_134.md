# Webex App Secrets detected in code
RuleID: APPSEC_SECRET_134
Sev: LOW
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-134

## Impact

The Webex App Secret controls content encryption keys. A leaked Secret is a Critical Risk that compromises the Zero-Trust Security model, enabling attackers to access meeting encryption keys or force a Key Revocation event, denying legitimate users access to confidential data.

## How to Fix

[shared B0250]
