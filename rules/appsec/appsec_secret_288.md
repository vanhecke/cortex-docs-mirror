# Base64 AWS IAM Access Key detected in code
RuleID: APPSEC_SECRET_288
Sev: HIGH
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-288

## Impact

A Base64 encoded AWS IAM Access Key is the public identifier component of the IAM credential pair. While less sensitive than the secret key, its exposure aids an attacker in profiling the targeted account, providing the necessary ID component to exploit a potential Secret Key leak. (Base64 encoding is not encryption).

## How to Fix

[shared B0252]
