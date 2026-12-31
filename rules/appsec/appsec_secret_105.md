# Frame IO Token detected in code
RuleID: APPSEC_SECRET_105
Sev: LOW
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-105

## Impact

A Frame.io Token grants authentication for API requests to the video collaboration platform. Exposure allows an attacker to gain unauthorized access to media projects, potentially leading to the exposure of sensitive video data or manipulation of content.

## How to Fix

[shared B0251]
