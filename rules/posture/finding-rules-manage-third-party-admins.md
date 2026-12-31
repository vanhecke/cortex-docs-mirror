# Manage Third-Party Admins
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: OKTA_INSTANCE
FID: 160000084
FType: Manage Third-Party Admins is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/manage-third-party-admins

## Description

This organization contains third-party administrators that need to be fully excluded from all Okta communications, including admin-related system notifications. Once enabled, you can exclude individual administrators from communications by editing their administrator records. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: In the Admin Console, go to Settings > Account. Click "Edit" on Third-Party Admins. Select the checkbox, and then click Save.
