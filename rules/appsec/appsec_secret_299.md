# Azure SignalR Connection String detected in code
RuleID: APPSEC_SECRET_299
Sev: MEDIUM
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-299

## Impact

The Azure SignalR Connection String grants access to the SignalR Service. Exposure allows an attacker to connect to the service, pushing fake data to clients or compromising the integrity of the real-time communication.

## How to Fix

[shared B0247]
