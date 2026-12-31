# Identity - Users can create security groups
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_ENTRAID_TENANT
FID: 160001320
FType: Identity - Users can create security groups is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/identity-users-can-create-security-groups

## Description

Setting this option to No prevents users from creating security groups. Those users assigned at least the User Administrators role can still create security groups. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Login to Entra Admin Portal (https://entra.microsoft.com/). Navigate to Identity->Users->User Settings from left panel. Navigate to Default user role permissions section. Toggle the switch "Users can create security groups" to disable. Click on "Save".
