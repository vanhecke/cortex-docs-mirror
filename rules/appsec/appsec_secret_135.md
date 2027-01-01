# Lacework API Keys detected in code
RuleID: APPSEC_SECRET_135
Sev: LOW
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-135

## Impact

The Lacework API Key (KeyID) is the identifier component used for server-to-server interaction with the Cloud Security Posture Management (CSPM) platform. Its exposure provides an attacker with a critical component for identity validation, significantly aiding attempts to compromise the paired Secret and gain unauthorized insight into your cloud security posture.

## How to Fix

[shared B0248]
