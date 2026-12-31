# Project service hook sent over unencrypted channel
RuleID: APPSEC_CICD_183
Sev: LOW
Cat: Data Protection
Tags: cortex-cloud; appsec
src: ci-cd-security/data-protection/appsec-cicd-183

## Impact

The project sends events to a webhook over an unencrypted channel. An attacker executing a man-in-the-middle attack can steal or modify the data sent to the webhook.

## Recommended Solution - Buildtime

Only use webhooks that support encryption in transit protocols.
