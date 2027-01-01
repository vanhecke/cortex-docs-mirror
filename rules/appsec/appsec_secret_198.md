# Splunk authentication token detected in code
RuleID: APPSEC_SECRET_198
Sev: MEDIUM
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-198

## Impact

The Splunk Authentication Token grants access to sensitive operational data, security logs (SIEM data), and application metrics. An attacker can use this data for reconnaissance, or manipulate/delete logs to mask their activities.

## How to Fix

[shared B0247]
