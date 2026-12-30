# Webhooks sent over unencrypted channel detected

ID: appsec/appsec_cicd_12
Severity: Low
Tags: cortex-cloud, appsec

The repository sends events to a webhook over an unencrypted layer. An attacker executing a man-in-the-middle attack can steal or modify the data sent to the webhook.

## Response

Only use webhooks that support encryption in transit protocols.
