# A pipeline is using a rejected tool within a Remote Script
RuleID: APPSEC_CICD_351
Sev: CRITICAL
Cat: Pipeline Configuration
Tags: cortex-cloud; appsec
src: ci-cd-security/pipeline-configuration/appsec-cicd-351

## Impact

A Supply Chain Tool which is used within a Remote Script is in Rejected status in the Cortex-Cloud Supply Chain Tools portal, yet, it is still being used in a pipeline
