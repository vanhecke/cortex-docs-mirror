# Audit Trail is enabled
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DATADOG_TENANT
FID: 160000246
FType: Audit Trail is is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/audit-trail-is-enabled

## Description

As an administrator or security team member, you can use Datadog Audit Trail to see who is using Datadog within your organization and the context in which they are using Datadog. As an individual, you can see a stream of your own actions, too. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Navigate to Organization settings. Under Compliance Click on Audit Trail Settings. Click enable.
