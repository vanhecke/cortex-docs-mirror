# A deprecated Jenkins plugin is used on a Jenkins Instance
RuleID: APPSEC_CICD_349
Sev: CRITICAL
Cat: Pipeline Configuration
Subcat: 3rd Party Services
Tags: cortex-cloud; appsec
src: ci-cd-security/pipeline-configuration/appsec-cicd-349

## Impact

A deprecated Jenkins plugin is used in a Jenkins Instance. When a plugin is deprecated, it is often because the maintainer has stopped updating it. If a new security flaw is discovered in the plugin, there will be no official patch to fix it. Moreover, hackers specifically look for known vulnerabilities in older software versions. A single deprecated plugin can serve as an entry point for an attacker to gain control over your entire CI/CD pipeline.
