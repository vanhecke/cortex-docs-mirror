# Organization webhook SSL verification is disabled

ID: appsec/appsec_cicd_30
Severity: Low
Tags: cortex-cloud, appsec

SSL Verification is disabled for an organization webhook, which instructs GitHub to not verify the identity of the remote server. The lack of verification can enable attackers to perform a Man In The Middle attack, and to expose the transmitted data.

## Response

To enable SSL Verification for a webhook: Browse to the organization Settings. Under Webhooks, select the relevant webhook. Check the Enable SSL verification setting.
