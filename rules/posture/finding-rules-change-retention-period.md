# Change Retention Period
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DATADOG_TENANT
FID: 160000247
FType: Change Retention Period is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/change-retention-period

## Description

Length of time that audit events will remain within Datadog. Changing retention period for Audit Trail does not affect pricing. Recommended Value: At most [ 90 ]

## Remediation

Remediation Instructions: Navigate to Organization settings. Under Compliance Click on Audit Trail Settings. Click on Change Retention Period. Select the new retention period and click Save.
