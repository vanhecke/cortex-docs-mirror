# Alchemy API Key detected in code
RuleID: APPSEC_SECRET_347
Sev: LOW
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-347

## Impact

The Alchemy API Key connects DApps to the blockchain via RPC nodes. Exposure is a High Risk allowing an attacker to spam the node endpoint, exhaust compute units (CUs), and effectively take your decentralized application offline.

## How to Fix

[shared B0247]
