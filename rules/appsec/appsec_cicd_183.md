# Project service hook sent over unencrypted channel

ID: appsec/appsec_cicd_183
Severity: Low
Tags: cortex-cloud, appsec

The project sends events to a webhook over an unencrypted channel. An attacker executing a man-in-the-middle attack can steal or modify the data sent to the webhook.

## Response

Only use webhooks that support encryption in transit protocols.
