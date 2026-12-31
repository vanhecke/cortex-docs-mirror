# Allow external users to remove themselves from your organization (recommended)
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_ENTRAID_TENANT
FID: 160001324
FType: Allow external users to remove themselves from your organization (recommended) is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-external-users-to-remove-themselves-from-your-organization-recommended

## Description

Yes means that the end user can leave the organization without approval from the admin. No means that the end user will be guided to review the privacy statement and/or contact the privacy contact for approval to leave. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Login to Entra Admin Portal (https://entra.microsoft.com/). Navigate to Identity->Users->User Settings from left panel. Navigate to External users. Navigate to External user leave settings section. Click on "Yes" under "Allow external users to remove themselves from your organization". Click on "Save".
