# Aiven API Key detected in code
RuleID: APPSEC_SECRET_289
Sev: HIGH
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-289

## Impact

The Aiven API Key grants administrative access for managing data services (e.g., Kafka, PostgreSQL, M3) across multiple cloud providers. Exposure allows an attacker to manage the cloud data infrastructure, leading to database compromises, massive data exfiltration, or the deletion/disruption of critical production data services.

## How to Fix

[shared B0252]
