# Organization webhook SSL verification is disabled
RuleID: APPSEC_CICD_30
Sev: LOW
Cat: Data Protection
Tags: cortex-cloud; appsec
src: ci-cd-security/data-protection/appsec-cicd-30

## Impact

SSL Verification is disabled for an organization webhook, which instructs GitHub to not verify the identity of the remote server. The lack of verification can enable attackers to perform a Man In The Middle attack, and to expose the transmitted data.

## Recommended Solution - Buildtime

To enable SSL Verification for a webhook: Browse to the organization Settings. Under Webhooks, select the relevant webhook. Check the Enable SSL verification setting.
