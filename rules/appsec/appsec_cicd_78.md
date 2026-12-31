# GitLab CI/CD accesses cloud provider using insecure long-term credentials
RuleID: APPSEC_CICD_78
Sev: MEDIUM
Cat: Credential Hygiene
Tags: cortex-cloud; appsec
src: ci-cd-security/credential-hygiene/appsec-cicd-78

## Impact

Long-term credentials intended to be used by GitLab CI/CD to authenticate to a cloud provider account are stored on GitLab as variables. This increases the impact of credential theft, since stolen credentials can be used long after a pipeline run is complete.
