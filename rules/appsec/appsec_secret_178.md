# Azure Subscription Key detected in code
RuleID: APPSEC_SECRET_178
Sev: HIGH
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-178

## Impact

An Azure Subscription Key grants programmatic access to a wide range of Azure services and APIs within the subscription boundary. Exposure of this key allows an attacker to provision, modify, and delete resources, leading to unauthorized infrastructure changes, severe financial liabilities, and large-scale data exfiltration. This is a Critical Compromise.

## How to Fix

[shared B0248]
