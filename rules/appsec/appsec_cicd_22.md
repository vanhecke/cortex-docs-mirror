# User account is missing 2FA
RuleID: APPSEC_CICD_22
Sev: HIGH
Cat: IAM
Tags: cortex-cloud; appsec
src: ci-cd-security/identity-access-management/appsec-cicd-22

## Impact

2FA is not configured for the user account. If the user's credentials are compromised, an adversary will be able to use the user's credentials to access the system.

## Recommended Solution - Buildtime

Ensure 2FA is configured for the vulnerable user account. For additional information on configuring 2FA in GitHub, refer to: https://docs.github.com/en/github/authenticating-to-github/configuring-two-factor-authentication.
