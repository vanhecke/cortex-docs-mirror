# An archived GitHub action is used
RuleID: APPSEC_CICD_343
Sev: CRITICAL
Cat: Pipeline Configuration
Subcat: 3rd Party Services
Tags: cortex-cloud; appsec
src: ci-cd-security/pipeline-configuration/appsec-cicd-343

## Impact

The GitHub Workflow utilizes a specific step powered by an external Action repository that has been officially marked as Archived by its maintainer. Because archived repositories are read-only, this component will no longer receive security patches or compatibility updates, creating a static vulnerability within your Software Supply Chain.
