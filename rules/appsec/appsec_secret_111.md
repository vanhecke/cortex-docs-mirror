# Microsoft Teams webhook detected in code
RuleID: APPSEC_SECRET_111
Sev: LOW
Cat: Third-Party Services
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-111

## Impact

A Microsoft Teams Webhook URL allows services to post messages to a specific channel. Exposure allows anyone with the URL to post messages, leading to channel spamming, disruption of alerts, and potential brand damage or information chaos.

## How to Fix

[shared B0251]
