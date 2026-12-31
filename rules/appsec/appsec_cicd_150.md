# Secrets found in BitBucket webhook URL
RuleID: APPSEC_CICD_150
Sev: HIGH
Cat: Credential Hygiene
Tags: cortex-cloud; appsec
src: ci-cd-security/credential-hygiene/appsec-cicd-150

## Impact

Including secrets in a webhook URL comes with risks: • Third party systems logging webhook URLs could gain access to the secrets included in the URL • When part of an unencrypted HTTP request, a webhook URL exposes the secret to anyone with access to the traffic such as cache servers and firewalls • Placing secrets in a webhook URL makes it more difficult to rotate them An attacker could use these secrets to gain unauthorized access to services that are used to authenticate the webhook against.
