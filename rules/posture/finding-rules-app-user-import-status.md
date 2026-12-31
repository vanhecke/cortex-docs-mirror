# App user import status
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: OKTA_INSTANCE
FID: 160000089
FType: App user import status is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/app-user-import-status

## Description

In Okta, the "App user import status" notification is typically part of the global notifications feature; this can be enabled to alert administrators or users when an app user import process completes or encounters issues. These notifications are useful for tracking the status of bulk imports of users into applications within Okta. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log in to the Okta Admin Console with the Admin account. Navigate to Settings > Account. In the Admin email notifications section, click on "Edit" and then go to the Global notifications. Checkbox app user import status. Click Save.
