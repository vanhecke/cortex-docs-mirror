# CircleCI accesses cloud provider using insecure long-term credentials
RuleID: APPSEC_CICD_87
Sev: MEDIUM
Cat: Credential Hygiene
Tags: cortex-cloud; appsec
src: ci-cd-security/credential-hygiene/appsec-cicd-87

## Impact

CircleCI uses long-term credentials to authenticate cloud service providers when running pipeline jobs. These credentials are stored as environment variables in CircleCI. Attackers who gain access to a user with write permissions can expose these secrets, allowing them long term access to the cloud service provider.
