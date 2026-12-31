# Single sign-on (SSO)
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CLICKUP_ACCOUNT
FID: 160003061
FType: SSO is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/single-sign-on-sso-clickup-account-8efc4294-88c3-44b8-b9ed-834ebc3c7ace

## Description

This setting allows SSO users to connect their ClickUp Workspace using credentials from the SSO identity provider (IDP). Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Profile icon' at the bottom left corner. Click on any workspace. Click on the 'Settings' option. Click on the 'Security & Permissions' option from the left panel. Navigate to the 'Single sign-on (SSO)' section. Select the suggested value for the 'Single sign-on (SSO)' radio button.
