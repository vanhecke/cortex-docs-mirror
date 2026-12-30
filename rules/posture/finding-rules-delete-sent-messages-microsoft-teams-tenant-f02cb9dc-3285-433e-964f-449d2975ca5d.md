# Delete sent messages

ID: posture/finding-rules-delete-sent-messages-microsoft-teams-tenant-f02cb9dc-3285-433e-964f-449d2975ca5d
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This setting allows team members to delete sent messages. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Teams" tab in the left panel by clicking on it. Click and navigate to "Manage teams". Click on the team from the list to change its configuration. Click on "Edit" button beside "Member permissions". Toggle the switch "Delete sent messages" to select the recommended value. Click on "Apply".
