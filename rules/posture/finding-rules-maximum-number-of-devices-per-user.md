# Maximum number of devices per user
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_ENTRAID_TENANT
FID: 160001316
FType: Maximum number of devices per user is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/maximum-number-of-devices-per-user

## Description

This setting will allow users to select the maximum number of Azure AD joined or Azure AD registered devices that a user can have in Azure AD. Recommended Value: Should be equal to [ 5 ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Microsoft Entra ID' under 'Azure Services'. Click on 'Devices' from left menu. Click on 'Device settings' from left menu. Select the suggested value for 'Maximum number of devices per user' from dropdown. Click on save button.
