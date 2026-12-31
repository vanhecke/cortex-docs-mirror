# OVH keys detected in code
RuleID: APPSEC_SECRET_216
Sev: MEDIUM
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-216

## Impact

OVH Keys (API key, public key, and confidential secret) are used to authenticate and authorize access to the cloud services and infrastructure. Exposure of these keys grants an attacker unauthorized control over OVH resources, leading to data breaches, unauthorized resource management, and potential service outage.

## How to Fix

[shared B0252]
