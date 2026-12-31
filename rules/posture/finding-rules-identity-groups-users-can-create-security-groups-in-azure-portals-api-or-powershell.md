# Identity - Groups - Users can create security groups in Azure portals, API or PowerShell
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_ENTRAID_TENANT
FID: 160001325
FType: Identity - Groups - Users can create security groups in Azure portals, API or PowerShell is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/identity-groups-users-can-create-security-groups-in-azure-portals-api-or-powershell

## Description

All users in your Microsoft Entra organization are allowed to create new security groups and add members to these groups in the Azure portal, API, or PowerShell. These new groups also show up in the Access Panel for all other users. If the policy setting on the group allows it, other users can create requests to join these groups. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Login to Entra Admin Portal (https://entra.microsoft.com/). Navigate to Identity->Groups->Group Settings from left panel. Navigate to Security Groups. Click on "Yes" against "Users can create security groups in Azure portals, API or PowerShell" under "Security Groups". Click on "Save".
