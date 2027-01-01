# Crates API Token detected in code
RuleID: APPSEC_SECRET_96
Sev: MEDIUM
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-96

## Impact

The Crates API Token is used to authenticate publishing and managing packages on the Rust package registry (crates.io). Exposure of this token allows for the manipulation of published crates, creating a severe supply chain risk for Rust projects.

## How to Fix

[shared B0246]
