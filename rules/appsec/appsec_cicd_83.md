# GitLab branch protection rule allows push to default branch
RuleID: APPSEC_CICD_83
Sev: LOW
Cat: Flow Control Mechanism
Tags: cortex-cloud; appsec
src: ci-cd-security/flow-control-mechanism/appsec-cicd-83

## Impact

A user with write access can push malicious code to the default branch of an actively used repository*, without having to go through an approval cycle. This code is likely to flow through the pipeline to production systems. * An actively used repository is defined as having at least two contributors, over 50 commits, and has been updated in the last 90 days.
