# Block OneDrive for Business sync from unmanaged devices

ID: posture/finding-rules-block-onedrive-for-business-sync-from-unmanaged-devices
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Block OneDrive for Business sync from unmanaged devices to ensure that only managed and secure devices can synchronize with OneDrive for Business. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: To block the sync client on unmanaged devices, use the Microsoft 365 Admin Center: Navigate to Microsoft 365 administration portal (https://admin.microsoft.com), Click on All Admin Centers and then Show All, then SharePoint. Now click Settings followed by OneDrive - Sync Check the Allow syncing only on computers joined to specific domains Use the Get-ADDomain PowerShell command to obtain the GUID from each domain then add them to the box. Click Save
