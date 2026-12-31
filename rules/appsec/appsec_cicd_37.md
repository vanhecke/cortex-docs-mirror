# BitBucket repository webhook SSL verification is disabled
RuleID: APPSEC_CICD_37
Sev: LOW
Cat: Data Protection
Tags: cortex-cloud; appsec
src: ci-cd-security/data-protection/appsec-cicd-37

## Impact

SSL Verification is disabled for a repository webhook, which instructs Bitbucket to not verify the identity of the remote server. The lack of verification enables attackers to perform a Man In The Middle attack, and to expose the transmitted data.
