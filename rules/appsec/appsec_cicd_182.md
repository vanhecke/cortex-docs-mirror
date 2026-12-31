# Project service hook SSL verification is disabled
RuleID: APPSEC_CICD_182
Sev: LOW
Cat: Data Protection
Tags: cortex-cloud; appsec
src: ci-cd-security/data-protection/appsec-cicd-182

## Impact

SSL Verification is disabled for a project service hook, which instructs Azure Repos to not verify the identity of the remote server. The lack of verification enables attackers to perform a Man In The Middle attack, and to expose the transmitted data.

## Recommended Solution - Buildtime

To enable SSL Verification for a service hook: In Azure Repos, browse to Project Settings. Under Service hooks, select the relevant webhook. Uncheck the Accept untrusted SSL certificates setting.
