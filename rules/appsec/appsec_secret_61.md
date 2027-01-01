# Python Package Index Key detected in code
RuleID: APPSEC_SECRET_61
Sev: HIGH
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-61

## Impact

The Python Package Index (PyPI) Key is an API token used for publishing, modifying, or deleting Python packages. Compromise of this key represents a critical supply chain risk, allowing an attacker to inject malicious code into widely consumed libraries.

## How to Fix

[shared B0246]
