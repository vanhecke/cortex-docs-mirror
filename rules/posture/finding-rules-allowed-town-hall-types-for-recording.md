# Allowed town hall types for recording

ID: posture/finding-rules-allowed-town-hall-types-for-recording
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

When On, organizers can publish any town hall recordings. Recommended Value: Should be equal to [ InviteOnly ]

## Response

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Meetings" tab in the left panel by clicking on it. Click and navigate to "Events policies". Click on "Global (Org-wide default)" policy. From the dropdown "Allowed town hall types for recordings" select "Invite Only". Click on "Save".
