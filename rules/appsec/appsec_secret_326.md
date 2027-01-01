# Shippo API token was detected in code
RuleID: APPSEC_SECRET_326
Sev: HIGH
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-326

## Impact

The Shippo API Token connects your application to multi-carrier shipping networks. Exposure is a High Financial Risk allowing an attacker to generate fraudulent shipping labels on your account or harvest customer physical address data from shipment histories.

## How to Fix

[shared B0247]
