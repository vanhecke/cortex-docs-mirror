# Audit log not installed on Jenkins
RuleID: APPSEC_CICD_9
Sev: LOW
Cat: Logging
Tags: cortex-cloud; appsec
src: ci-cd-security/logging-and-visibility/appsec-cicd-9

## Impact

An audit log is a useful tool for monitoring and auditing, and can assist with detecting and investigating security incidents. Jenkins does not offer an audit log in its core version, while this capability is offered by dedicated plugins. No such plugin was found installed in the Jenkins instance.

## Recommended Solution - Buildtime

Install a plugin to audit actions performed on Jenkins, such as Audit Trail.
