# DigitalOcean Personal Access Token v1 detected in code
RuleID: APPSEC_SECRET_308
Sev: MEDIUM
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-308

## Impact

The DigitalOcean Personal Access Token (PAT) grants programmatic access to manage resources like Droplets, Networks, and Kubernetes clusters. Exposure allows an attacker to unauthorizedly manage or destroy infrastructure, resulting in data breaches, operational disruption, and financial abuse of cloud resources. This is a Critical Compromise.

## How to Fix

[shared B0252]
