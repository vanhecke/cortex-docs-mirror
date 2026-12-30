# Delete sent messages

ID: posture/finding-rules-delete-sent-messages-microsoft-teams-tenant-8ac3c89d-5f48-4141-9070-dddc1aaa32d3
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

When this setting is On, users can delete messages they send in chat. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Messaging" tab in the left panel by clicking on it. Click and navigate to "Messaging policies". Click on "Global (Org-wide default)" policy. Toggle the switch "Delete sent messages" to select the recommended value. Click on "Save".
