# Identity - Users can create security groups

ID: posture/finding-rules-identity-users-can-create-security-groups
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Setting this option to No prevents users from creating security groups. Those users assigned at least the User Administrators role can still create security groups. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Login to Entra Admin Portal (https://entra.microsoft.com/). Navigate to Identity->Users->User Settings from left panel. Navigate to Default user role permissions section. Toggle the switch "Users can create security groups" to disable. Click on "Save".
