# Clojars Deploy Token detected in code
RuleID: APPSEC_SECRET_106
Sev: MEDIUM
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-106

## Impact

A Clojars Deploy Token authenticates individuals to publish or manage artifacts in the Clojars repository. Exposure of this secret allows an attacker to impersonate an authorized user, leading to unauthorized publication, modification, or deletion of library artifacts, which is a severe form of supply chain attack.

## How to Fix

[shared B0246]
