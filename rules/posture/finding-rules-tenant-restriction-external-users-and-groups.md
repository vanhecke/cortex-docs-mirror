# Tenant restriction -> External users and groups

ID: posture/finding-rules-tenant-restriction-external-users-and-groups
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Tenant restrictions lets you control whether your users can access external applications from your network or devices using external accounts, including accounts issued to them by external organizations and accounts they've created in unknown tenants. Below, select which external applications to allow or block. These default settings apply to all external Microsoft Entra tenants except those with organization-specific settings. Recommended Value: Should be equal to [ blocked ]

## Response

Remediation Instructions: Login to Entra Admin Portal (https://entra.microsoft.com/). Navigate to Identity->External Identities ->Cross-tenant access settings from left panel. Navigate to Default settings. Click on "Edit tenant restrictions defaults" under "Tenant restrictions". Navigate to "External users and groups" tab. Select "Block access" under Access status. Click on "Save".
