# Identity - Guest user access restrictions
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_ENTRAID_TENANT
FID: 160001321
FType: Identity - Guest user access restrictions is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/identity-guest-user-access-restrictions

## Description

Setting this option to Guest users have the same access as members grants all member user permissions to guest users by default. Recommended Value: Should be equal to [ Guest user access is restricted to properties and memberships of their own directory objects (most restrictive) ]

## Remediation

Remediation Instructions: Login to Entra Admin Portal (https://entra.microsoft.com/). Navigate to Identity->Users->User Settings from left panel. Navigate to Guest user access. Select the radio "Guest user access is restricted to properties and memberships of their own directory objects (most restrictive)" against "Guest user access restrictions". Click on "Save".
