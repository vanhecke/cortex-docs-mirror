# Block incoming caller ID

ID: posture/finding-rules-block-incoming-caller-id
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Turn on this setting to block the caller ID of incoming calls from being displayed. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Voice" tab in the left panel by clicking on it. Click and navigate to "Caller ID policies". Click on "Global (Org-wide default)" policy. Toggle the "Block incoming caller ID" to recommended value. Click on "Save".
