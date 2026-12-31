# Tenant restriction -> External Applications
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_ENTRAID_TENANT
FID: 160001337
FType: Tenant restriction -> External Applications is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/tenant-restriction-external-applications

## Description

Tenant restrictions lets you control whether your users can access external applications from your network or devices using external accounts, including accounts issued to them by external organizations and accounts they've created in unknown tenants. Below, select which external applications to allow or block. These default settings apply to all external Microsoft Entra tenants except those with organization-specific settings. Recommended Value: Should be equal to [ blocked ]

## Remediation

Remediation Instructions: Login to Entra Admin Portal (https://entra.microsoft.com/). Navigate to Identity->External Identities ->Cross-tenant access settings from left panel. Navigate to Default settings. Click on "Edit tenant restrictions defaults" under "Tenant restrictions". Navigate to "External applications" tab. Select "Block access" under Access status. Click on "Save".
