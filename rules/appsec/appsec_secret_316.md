# Slack Workflow Webhook URL detected in code
RuleID: APPSEC_SECRET_316
Sev: LOW
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-316

## Impact

A Slack Workflow Webhook URL allows services to post messages or trigger actions in a specific channel. Exposure allows anyone with the URL to post messages or trigger the associated workflow, leading to channel spamming or disruption.

## How to Fix

[shared B0247]
