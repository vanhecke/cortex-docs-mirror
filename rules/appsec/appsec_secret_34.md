# DigitalOcean Token detected in code
RuleID: APPSEC_SECRET_34
Sev: HIGH
Cat: Cloud Service Provider Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-34

## Impact

A DigitalOcean Personal Access Token (PAT) grants programmatic access to manage resources like Droplets, Networks, and Kubernetes clusters. Exposure allows an attacker to unauthorizedly manage or destroy infrastructure, resulting in data breaches, operational disruption, and financial abuse of cloud resources.

## How to Fix

[shared B0248]
