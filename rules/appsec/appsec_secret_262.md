# Slack Webhook URL detected in code
RuleID: APPSEC_SECRET_262
Sev: LOW
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-262

## Impact

A Slack Webhook URL allows services to post messages to a specific channel. Exposure allows anyone with the URL to post messages, leading to channel spamming, disruption of alerts, and potential brand damage or information chaos.

## How to Fix

[shared B0247]
