# GitLab deploy keys assigned with write permissions
RuleID: APPSEC_CICD_27
Sev: LOW
Cat: Pipeline Based Access Controls
Tags: cortex-cloud; appsec
src: ci-cd-security/pipeline-based-access-controls/appsec-cicd-27

## Impact

Deploy keys created on GitLab projects are assigned with write permissions. An attacker that obtains access to a deploy key with write permissions has excessive abilities on the project, such as editing the code of its repository.
