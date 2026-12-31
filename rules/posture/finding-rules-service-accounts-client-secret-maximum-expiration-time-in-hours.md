# Service Accounts Client Secret Maximum Expiration Time (In hours)
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MONGODB_ATLAS_ORGANIZATION
FID: 160001306
FType: Service Accounts Client Secret Maximum Expiration Time (In hours) is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/service-accounts-client-secret-maximum-expiration-time-in-hours

## Description

Manage the maximum allowed expiration for client secrets created for Atlas service accounts. You can still change individual client secret expiration time when managing the service account. Recommended Value: At most [ 2160 ]

## Remediation

Remediation Instructions: Log into the application. Select an organization by clicking the dropdown menu in the upper left corner. Click on the 'Organization Settings' option from the bottom of the left side panel. Edit the 'Service Accounts Client Secret Maximum Expiration Time' to the suggested value.
