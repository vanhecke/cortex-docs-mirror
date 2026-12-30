# BitBucket webhooks sent over unencrypted channel

ID: appsec/appsec_cicd_14
Severity: Low
Tags: cortex-cloud, appsec

The repository sends events to a webhook over an unencrypted layer. An attacker executing a man-in-the-middle attack can steal or modify the data sent to the webhook.
