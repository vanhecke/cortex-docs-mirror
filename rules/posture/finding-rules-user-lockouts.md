# User lockouts
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: OKTA_INSTANCE
FID: 160000087
FType: User lockouts is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/user-lockouts

## Description

Okta admins may want to enable or disable lockout emails for their end-users. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the Okta Admin Console using the Admin Account. Navigate to Settings > Account. In the admin email notifications section, click on "Edit," then go to the global notifications. Checkbox for user lockouts. Click, save.
