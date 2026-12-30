# Identity - Restrict non-admin users from creating tenants

ID: posture/finding-rules-identity-restrict-non-admin-users-from-creating-tenants
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Users can create tenants in the Microsoft Entra ID and Microsoft Entra administration portal under Manage tenant. Setting this option to Yes restricts creation of Microsoft Entra tenants to anyone assigned at least the Tenant Creator role. Setting this option to No allows nonadmin users to create Microsoft Entra tenants. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Login to Entra Admin Portal (https://entra.microsoft.com/). Navigate to Identity->Users->User Settings from left panel. Navigate to Default user role permissions section. Toggle the switch "Restrict non-admin users from creating tenants" to enable/. Click on "Save".
