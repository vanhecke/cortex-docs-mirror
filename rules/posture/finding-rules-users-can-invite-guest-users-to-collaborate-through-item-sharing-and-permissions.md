# Users can invite guest users to collaborate through item sharing and permissions
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: POWER_BI_TENANT
FID: 160003075
FType: Users can invite guest users to collaborate through item sharing and permissions is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/users-can-invite-guest-users-to-collaborate-through-item-sharing-and-permissions

## Description

Users can collaborate with people outside the organization by sharing Fabric items with them and granting them permission to access those items. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Visit Power BI using this url - https://app.powerbi.com/ Navigate to settings page from right panel. Click on Admin portal Choose the Tenant settings tab. Click on the 'Users can invite guest users to collaborate through item sharing and permissions' under Export and sharing settings Toggle to the suggested recommended value.
