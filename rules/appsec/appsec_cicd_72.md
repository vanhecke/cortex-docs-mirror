# Project webhook SSL verification disabled
RuleID: APPSEC_CICD_72
Sev: LOW
Cat: Data Protection
Tags: cortex-cloud; appsec
src: ci-cd-security/data-protection/appsec-cicd-72

## Impact

SSL Verification is disabled for a project webhook, which instructs GitLab to not verify the identity of the remote server. The lack of verification enables attackers to perform a Man In The Middle attack, and to expose the transmitted data.

## Recommended Solution - Buildtime

Enable SSL Verification for the webhook: Browse to the project Settings. Under Webhooks, select the relevant webhook, and select Edit. Check the Enable SSL verification setting.
