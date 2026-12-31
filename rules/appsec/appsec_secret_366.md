# VirusTotal API Key detected in code
RuleID: APPSEC_SECRET_366
Sev: LOW
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-366

## Impact

The VirusTotal API Key grants access to malware intelligence. Exposure is a Medium Risk allowing an attacker to burn through your daily query limits, leaving your SOC (Security Operations Center) unable to vet suspicious files during an actual incident.

## How to Fix

[shared B0251]
