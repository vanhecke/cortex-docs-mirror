# Owners can delete sent messages

ID: posture/finding-rules-owners-can-delete-sent-messages
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

When On, team owners can delete channel messages or posts that users have sent. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Messaging" tab in the left panel by clicking on it. Click and navigate to "Messaging policies". Click on "Global (Org-wide default)" policy. Use the toggle "Owners can delete sent messages" to select the recommended value. Click on "Save".
