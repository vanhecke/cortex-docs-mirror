# Override the caller ID policy

ID: posture/finding-rules-override-the-caller-id-policy
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Turn on this setting to let users override the settings in the policy regarding displaying their number to callees or not. Users can then choose whether or not to display their caller ID. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Voice" tab in the left panel by clicking on it. Click and navigate to "Caller ID policies". Click on "Global (Org-wide default)" policy. Toggle the "Override the caller ID policy" to recommended value. Click on "Save".
