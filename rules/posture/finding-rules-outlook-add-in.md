# Outlook add-in

ID: posture/finding-rules-outlook-add-in
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

When On, meeting organizers allow users to schedule private meetings from Outlook. Read more about the Teams Meeting add-in in Outlook. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Meetings" tab in the left panel by clicking on it. Click and navigate to "Meeting policies". Click on "Global (Org-wide default)" policy. Scroll to "Meeting scheduling" section and click to expand. Toggle the switch "Outlook add-in" to select the recommended value. Click on "Save".
