# Delete custom emojis

ID: posture/finding-rules-delete-custom-emojis
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

These settings enable and disable the editing and deletion of custom emojis and reactions for the users included in the messaging policy. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Messaging" tab in the left panel by clicking on it. Click and navigate to "Messaging policies". Click on "Global (Org-wide default)" policy. Toggle the switch "Delete custom emojis" to select the recommended value. Click on "Save".
