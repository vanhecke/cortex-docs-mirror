# Anonymous users can join a meeting after verifying

ID: posture/finding-rules-anonymous-users-can-join-a-meeting-after-verifying
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

If you select 'By email code', anonymous users can join a Teams meeting, but they must verify their email with a code first. To completely prevent anonymous users from joining meetings, this setting and the 'anonymous users can join a meeting' setting must both be turned off. Recommended Value: Should be equal to [ OneTimePasscode ]

## Response

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Meetings" tab in the left panel by clicking on it. Click and navigate to "Meeting policies". Click on "Global (Org-wide default)" policy. Scroll to "Meeting join & lobby" section and click to expand. Use the dropdown "Anonymous users can join a meeting after verifying" to select the recommended value. Click on "Save".
