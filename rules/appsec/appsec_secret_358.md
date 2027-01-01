# Duffel API Key detected in code
RuleID: APPSEC_SECRET_358
Sev: LOW
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-358

## Impact

The Duffel API Key provides access to airline reservation systems. Exposure is a High Financial Risk allowing an attacker to create fraudulent flight bookings or reservations, leading to direct monetary loss and chargeback fees.

## How to Fix

[shared B0247]
