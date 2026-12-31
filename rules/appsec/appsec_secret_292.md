# Tencent Cloud Secret ID detected in code
RuleID: APPSEC_SECRET_292
Sev: MEDIUM
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-292

## Impact

The Tencent Cloud Secret ID is the public identifier component of a Cloud API credential pair. Its exposure aids an attacker in identifying the cloud account and provides the necessary component for compromise. If paired with the Secret Key, it enables an attacker to make unauthorized API calls for data exfiltration, resource theft, or service disruption.

## How to Fix

[shared B0252]
