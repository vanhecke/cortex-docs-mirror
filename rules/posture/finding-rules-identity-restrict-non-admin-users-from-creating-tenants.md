# Identity - Restrict non-admin users from creating tenants
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_ENTRAID_TENANT
FID: 160001319
FType: Identity - Restrict non-admin users from creating tenants is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/identity-restrict-non-admin-users-from-creating-tenants

## Description

Users can create tenants in the Microsoft Entra ID and Microsoft Entra administration portal under Manage tenant. Setting this option to Yes restricts creation of Microsoft Entra tenants to anyone assigned at least the Tenant Creator role. Setting this option to No allows nonadmin users to create Microsoft Entra tenants. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Login to Entra Admin Portal (https://entra.microsoft.com/). Navigate to Identity->Users->User Settings from left panel. Navigate to Default user role permissions section. Toggle the switch "Restrict non-admin users from creating tenants" to enable/. Click on "Save".
