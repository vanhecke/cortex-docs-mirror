# A GitHub workflow is using action with CRITICAL severity CVE
RuleID: APPSEC_CICD_344
Sev: CRITICAL
Cat: Pipeline Configuration
Subcat: 3rd Party Services
Tags: cortex-cloud; appsec
src: ci-cd-security/pipeline-configuration/appsec-cicd-344

## Impact

The GitHub workflow which calls a 3rd party action with a CRITICAL severity CVE introduces a "weakest link" scenario where the build environment—and by extension, the production code—is exposed to exploitation through the automated workflow.
