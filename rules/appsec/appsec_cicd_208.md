# Push restrictions are not enforced on the default branch in GitHub
RuleID: APPSEC_CICD_208
Sev: LOW
Cat: System Configuration
Tags: cortex-cloud; appsec
src: ci-cd-security/system-configurations/appsec-cicd-208

## Impact

IP allow lists enable admins to restrict access to the organization's assets by listing IP/CIDR addresses that are allowed to access the organization’s resources. If an allow list is not configured, a malicious actor who has compromised an access token could access the organization’s resources from any IP address.
