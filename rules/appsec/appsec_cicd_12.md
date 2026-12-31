# Webhooks sent over unencrypted channel detected
RuleID: APPSEC_CICD_12
Sev: LOW
Cat: Data Protection
Tags: cortex-cloud; appsec
src: ci-cd-security/data-protection/appsec-cicd-12

## Impact

The repository sends events to a webhook over an unencrypted layer. An attacker executing a man-in-the-middle attack can steal or modify the data sent to the webhook.

## Recommended Solution - Buildtime

Only use webhooks that support encryption in transit protocols.
