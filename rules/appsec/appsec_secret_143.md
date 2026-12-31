# Contentful Content Delivery API Key detected in code
RuleID: APPSEC_SECRET_143
Sev: LOW
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-143

## Impact

The Contentful Content Delivery API Key is a read-only token for published content. Exposure grants a malicious actor read-only access to all published entries, risking unauthorized data exfiltration and potential Denial of Service (DoS) attack via unexpected server bills.

## How to Fix

[shared B0251]
