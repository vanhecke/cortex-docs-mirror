# Project webhook SSL verification disabled

ID: appsec/appsec_cicd_72
Severity: Low
Tags: cortex-cloud, appsec

SSL Verification is disabled for a project webhook, which instructs GitLab to not verify the identity of the remote server. The lack of verification enables attackers to perform a Man In The Middle attack, and to expose the transmitted data.

## Response

Enable SSL Verification for the webhook: Browse to the project Settings. Under Webhooks, select the relevant webhook, and select Edit. Check the Enable SSL verification setting.
