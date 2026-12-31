# A pipeline is using an unapproved tool within a Remote Script
RuleID: APPSEC_CICD_352
Sev: LOW
Cat: Pipeline Configuration
Tags: cortex-cloud; appsec
src: ci-cd-security/pipeline-configuration/appsec-cicd-352

## Impact

A Supply Chain Tool which is used within a Remote Script is in Pending status in the Cortex-Cloud Supply Chain Tools portal, yet, it is still being used in a pipeline
