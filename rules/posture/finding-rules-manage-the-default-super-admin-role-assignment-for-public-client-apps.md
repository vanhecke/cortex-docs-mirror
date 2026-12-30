# Manage the default super admin role assignment for public client apps

ID: posture/finding-rules-manage-the-default-super-admin-role-assignment-for-public-client-apps
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Automatically assign the super admin role to all newly created public client apps. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Login to the Okta Admin Console using your Admin Account. Navigate to Settings > Account. In the public client app, admins manage the default super admin role assignment for public client apps. Do not uncheck Automatically assign the Super Admin role to all newly created public client applications. Click save.
