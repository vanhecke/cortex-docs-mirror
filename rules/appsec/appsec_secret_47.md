# Terraform Cloud API Token detected in code
RuleID: APPSEC_SECRET_47
Sev: MEDIUM
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-47

## Impact

A Terraform Cloud API Token (User, Team, or Organization) grants programmatic access to the Terraform Cloud environment. Exposure provides an attacker with the ability to read, modify, or destroy your entire cloud infrastructure managed by Infrastructure-as-Code (IaC), posing an Extremely Critical and pervasive infrastructure risk.

## How to Fix

[shared B0252]
