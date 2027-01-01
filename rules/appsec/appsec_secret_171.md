# Docker Swarm Unlock Key detected in code
RuleID: APPSEC_SECRET_171
Sev: HIGH
Cat: Encryption Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-171

## Impact

The Docker Swarm Unlock Key is essential for cryptographic operations, including unlocking encrypted data and maintaining cluster integrity. Exposure of this key is a Critical Risk, allowing an attacker to bypass security controls, join unauthorized nodes, and potentially manipulate or shut down the entire containerized environment, leading to operational and data disruption.

## How to Fix

[shared B0248]
