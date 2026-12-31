# A Jenkins plugin with CRITICAL severity CVE is installed on a Jenkins Instance
RuleID: APPSEC_CICD_350
Sev: CRITICAL
Cat: Pipeline Configuration
Subcat: 3rd Party Services
Tags: cortex-cloud; appsec
src: ci-cd-security/pipeline-configuration/appsec-cicd-350

## Impact

A Jenkins plugin with a CRITICAL severity CVE is used in a Jenkins Instance. Using such plugin is a tier-one security risk. Because Jenkins often serves as the "keys to the kingdom"—holding credentials for production servers, cloud environments, and proprietary source code—a single vulnerable plugin can compromise your entire organization.
