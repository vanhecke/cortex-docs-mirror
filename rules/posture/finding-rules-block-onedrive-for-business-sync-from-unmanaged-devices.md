# Block OneDrive for Business sync from unmanaged devices
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000630
FType: OneDrive for Business sync from unmanaged devices is not blocked
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/block-onedrive-for-business-sync-from-unmanaged-devices

## Description

Block OneDrive for Business sync from unmanaged devices to ensure that only managed and secure devices can synchronize with OneDrive for Business. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: To block the sync client on unmanaged devices, use the Microsoft 365 Admin Center: Navigate to Microsoft 365 administration portal (https://admin.microsoft.com), Click on All Admin Centers and then Show All, then SharePoint. Now click Settings followed by OneDrive - Sync Check the Allow syncing only on computers joined to specific domains Use the Get-ADDomain PowerShell command to obtain the GUID from each domain then add them to the box. Click Save
