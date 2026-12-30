# Participants can share content in external meetings hosted by

ID: posture/finding-rules-participants-can-share-content-in-external-meetings-hosted-by
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

When this setting is set to Any org, your users with a Teams premium license can share content when attending any external meeting. When set to Trusted orgs and guests, these users can only share content when attending external meetings that orgs with domains specified on the External access page host. Recommended Value: Should be equal to [ Disabled ]

## Response

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Meetings" tab in the left panel by clicking on it. Click and navigate to "Meeting policies". Click on "Global (Org-wide default)" policy. Scroll to "Content sharing" section and click to expand. Use the dropdown "Participants can share content in external meetings hosted by" to select the recommended value. Click on "Save".
