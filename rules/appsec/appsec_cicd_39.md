# Repository webhook SSL verification is disabled

ID: appsec/appsec_cicd_39
Severity: Low
Tags: cortex-cloud, appsec

SSL Verification is disabled for a repository webhook, which instructs GitHub to not verify the identity of the remote server. The lack of verification enables attackers to perform a Man In The Middle attack, and to expose the transmitted data.

## Response

To enable SSL Verification for a webhook: Browse to the repository settings. Under Webhooks, click the relevant webhook. Check the Enable SSL Verification setting.
