# Block specific users from communicating with people in my organization

ID: posture/finding-rules-block-specific-users-from-communicating-with-people-in-my-organization
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

You can specify blocked users using a List object that contains either the user email or the MRI from the external user you want to block. The user in the list will not able to communicate with the internal users in your organization. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Users" tab in the left panel by clicking on it. Click on "External access" and go to "Organization settings" tab. Toggle the "Block specific users from communicating with people in my organization" switch. Add users to the blocked list. Click on "Save".
