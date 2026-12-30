# Users can edit call answering rules

ID: posture/finding-rules-users-can-edit-call-answering-rules
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This setting controls whether the user is allowed to configure voicemail call answering rules in Microsoft Teams. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Voice" tab in the left panel by clicking on it. Click and navigate to "Voicemail policies". Click on "Global (Org-wide default)" policy. Toggle the switch "Users can edit call answering rules" to select the recommended value. Click on "Save".
