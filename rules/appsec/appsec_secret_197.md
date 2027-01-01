# Azure DevOps personal access token detected in code
RuleID: APPSEC_SECRET_197
Sev: MEDIUM
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-197

## Impact

An Azure DevOps Personal Access Token (PAT) is a long-lived credential used to authenticate programmatic access to the DevOps platform. A leaked token grants an attacker the ability to impersonate the user, enabling them to access, modify, or delete code repositories, work items, and build pipelines, leading to significant supply chain and intellectual property risk.

## How to Fix

[shared B0246]
