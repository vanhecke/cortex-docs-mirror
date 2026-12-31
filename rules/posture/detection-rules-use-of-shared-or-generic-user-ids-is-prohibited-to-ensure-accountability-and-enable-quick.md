# Use of shared or generic user IDs is prohibited to ensure accountability and enable quick incident response
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: SSPM
Assets: MIRO_ORGANIZATION
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/use-of-shared-or-generic-user-ids-is-prohibited-to-ensure-accountability-and-enable-quick

## Description

Unique user IDs provide audit logging, ensuring that you can track down an individual user who performed an action that triggered a security event. To ensure that all users are accountable for their actions and to enable faster incident response, do not allow app access using a shared or generic user ID.

## Remediation

Miro: Miro Organization - Please follow steps below to remediate violation for : Organization level: Audit logs retention period in days
