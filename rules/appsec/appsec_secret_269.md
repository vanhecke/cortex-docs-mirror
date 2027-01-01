# Nessus Agent Key detected in code
RuleID: APPSEC_SECRET_269
Sev: MEDIUM
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-269

## Impact

The Nessus Agent Key is used by an Agent to link itself to the Manager console for vulnerability scanning. Exposure grants an attacker the ability to impersonate a legitimate agent or gain insights into the organization's vulnerability scanning schedule and results.

## How to Fix

[shared B0247]
