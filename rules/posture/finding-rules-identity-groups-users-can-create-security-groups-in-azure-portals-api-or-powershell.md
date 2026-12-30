# Identity - Groups - Users can create security groups in Azure portals, API or PowerShell

ID: posture/finding-rules-identity-groups-users-can-create-security-groups-in-azure-portals-api-or-powershell
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

All users in your Microsoft Entra organization are allowed to create new security groups and add members to these groups in the Azure portal, API, or PowerShell. These new groups also show up in the Access Panel for all other users. If the policy setting on the group allows it, other users can create requests to join these groups. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Login to Entra Admin Portal (https://entra.microsoft.com/). Navigate to Identity->Groups->Group Settings from left panel. Navigate to Security Groups. Click on "Yes" against "Users can create security groups in Azure portals, API or PowerShell" under "Security Groups". Click on "Save".
