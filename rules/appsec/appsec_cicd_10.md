# Vulnerable Jenkins plugins
RuleID: APPSEC_CICD_10
Sev: MEDIUM
Cat: System Configuration
Tags: cortex-cloud; appsec
src: ci-cd-security/system-configurations/appsec-cicd-10

## Impact

Jenkins plugins running on the Jenkins master node possess known vulnerabilities that can be exploited by an adversary with access to Jenkins.

## Recommended Solution - Buildtime

Update the vulnerable plugins to the latest version If the latest version does not have a fix, consider removing the plugin from Jenkins
