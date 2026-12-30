# Who can register

ID: posture/finding-rules-who-can-register
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Determines who can register for meetings (if Meeting registration is On) - Everyone or People in my organization. Recommended Value: Should be equal to [ EveryoneInCompany ]

## Response

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Meetings" tab in the left panel by clicking on it. Click and navigate to "Meeting policies". Click on "Global (Org-wide default)" policy. Scroll to "Meeting scheduling" section and click to expand. Use the dropdown "Who can register" to select the recommended value. Click on "Save".
