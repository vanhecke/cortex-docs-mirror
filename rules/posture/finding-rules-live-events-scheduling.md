# Live events scheduling

ID: posture/finding-rules-live-events-scheduling
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

When On, users in your organization can create and schedule live events in Teams. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Meetings" tab in the left panel by clicking on it. Click and navigate to "Live events policies". Click on "Global (Org-wide default)" policy. Toggle the "Live events scheduling" to recommended value. Click on "Save".
