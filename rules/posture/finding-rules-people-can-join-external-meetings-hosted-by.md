# People can join external meetings hosted by

ID: posture/finding-rules-people-can-join-external-meetings-hosted-by
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This setting controls which types of external Microsoft Teams meetings users in your org can join. Recommended Value: Should be equal to [ Disabled ]

## Response

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Meetings" tab in the left panel by clicking on it. Click and navigate to "Meeting policies". Click on "Global (Org-wide default)" policy. Scroll to "Meeting join & lobby" section and click to expand. Use the dropdown "People can join external meetings hosted by" to select the recommended value. Click on "Save".
