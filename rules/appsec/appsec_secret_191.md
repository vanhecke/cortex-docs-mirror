# Octopus Deploy API key detected in code
RuleID: APPSEC_SECRET_191
Sev: MEDIUM
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-191

## Impact

The Octopus Deploy API Key grants control over the deployment automation service. Exposure is a Critical Risk allowing malicious actors to manipulate deployment processes, potentially leading to unauthorized code deployment, severe service disruptions, and data breaches.

## How to Fix

[shared B0251]
