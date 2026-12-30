# Replace the caller ID with

ID: posture/finding-rules-replace-the-caller-id-with
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Set the caller ID to be displayed for users as User's number, Anonymous, or Resource account. Recommended Value: Should be equal to [ LineUri ]

## Response

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Voice" tab in the left panel by clicking on it. Click and navigate to "Caller ID policies". Click on "Global (Org-wide default)" policy. From the dropdown "Replace the caller ID with" select User's number. Click on "Save".
