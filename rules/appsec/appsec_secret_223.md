# SSH Password detected in code
RuleID: APPSEC_SECRET_223
Sev: MEDIUM
Cat: SSH Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-223

## Impact

SSH Passwords stored directly in code are a Critical Risk. Exposure allows anyone with access to the code to gain unauthorized access to servers, leading to data breaches, system control, and unauthorized remote execution.

## How to Fix

[shared B0250]
