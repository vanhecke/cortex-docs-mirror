# BitBucket webhooks sent over unencrypted channel
RuleID: APPSEC_CICD_14
Sev: LOW
Cat: Data Protection
Tags: cortex-cloud; appsec
src: ci-cd-security/data-protection/appsec-cicd-14

## Impact

The repository sends events to a webhook over an unencrypted layer. An attacker executing a man-in-the-middle attack can steal or modify the data sent to the webhook.
