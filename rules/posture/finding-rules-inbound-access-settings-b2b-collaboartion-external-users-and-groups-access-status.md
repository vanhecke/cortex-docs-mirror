# Inbound access settings - B2B Collaboartion - External users and groups - Access status
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_ENTRAID_TENANT
FID: 160001326
FType: Inbound access settings - B2B Collaboartion - External users and groups - Access status is not properly configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/inbound-access-settings-b2b-collaboartion-external-users-and-groups-access-status

## Description

B2B collaboration inbound access settings lets you collaborate with people outside of your organization by allowing them to sign in using their own identities. These users become guests in your Microsoft Entra tenant. You can invite external users directly or you can set up self-service sign-up so they can request access to your resources. Recommended Value: Should be equal to [ blocked ]

## Remediation

Remediation Instructions: Login to Entra Admin Portal (https://entra.microsoft.com/). Navigate to Identity->External Identities ->Cross-tenant access settings from left panel. Navigate to Default settings. Click on "Edit inbound defaults" under Inbound access settings. Navigate to B2B collaboration -> External users and groups. Select "Block access" under Access status. Click on "Save".
