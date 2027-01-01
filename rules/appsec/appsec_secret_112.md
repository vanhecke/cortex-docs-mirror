# Azure Functions HTTP Trigger Key detected in code
RuleID: APPSEC_SECRET_112
Sev: LOW
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-112

## Impact

An Azure Functions HTTP Trigger Key is essential for securing serverless resources and restricting public access to HTTP-triggered Azure Functions. Exposure of this key grants an attacker unauthorized access to function execution, potentially leading to data exposure, denial of service (DoS) via resource exhaustion, or unauthorized backend operations.

## How to Fix

[shared B0248]
