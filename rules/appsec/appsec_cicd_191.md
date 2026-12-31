# Forking of a private Azure repository is allowed
RuleID: APPSEC_CICD_191
Sev: MEDIUM
Cat: Data Protection
Tags: cortex-cloud; appsec
src: ci-cd-security/data-protection/appsec-cicd-191

## Impact

Forking is allowed on private repositories, allowing user accounts with ‘read’ permissions only to fork a repository to another project or user account. This could allow sensitive code to be inadvertently/intentionally leaked. Additionally, pull requests can be created from the forked repository to the original repository, which could potentially lead to the execution of malicious code on the CI, even by users with read-only permissions on the original repository.
