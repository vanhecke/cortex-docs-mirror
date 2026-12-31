# Organization's identity not confirmed with a verified badge
RuleID: APPSEC_CICD_188
Sev: LOW
Cat: System Configuration
Tags: cortex-cloud; appsec
src: ci-cd-security/system-configurations/appsec-cicd-188

## Impact

As the organization domain name is not verified, GitHub does not display a Verified Badge for it. Verifying a domain name with GitHub provides an additional layer of integrity to your organization by displaying a Verified Badge on the organization's profile, building trust and confidence both inside and outside of the organization.

## Recommended Solution - Buildtime

Ensure that your organization verifies its domain name. For more information on how to approve your domains refer to https://docs.github.com/en/enterprise-cloud@latest/admin/configuration/configuring-your-enterprise/verifying-or-approving-a-domain-for-your-enterprise.
