# Repository webhook SSL verification is disabled
RuleID: APPSEC_CICD_39
Sev: LOW
Cat: Data Protection
Tags: cortex-cloud; appsec
src: ci-cd-security/data-protection/appsec-cicd-39

## Impact

SSL Verification is disabled for a repository webhook, which instructs GitHub to not verify the identity of the remote server. The lack of verification enables attackers to perform a Man In The Middle attack, and to expose the transmitted data.

## Recommended Solution - Buildtime

To enable SSL Verification for a webhook: Browse to the repository settings. Under Webhooks, click the relevant webhook. Check the Enable SSL Verification setting.
