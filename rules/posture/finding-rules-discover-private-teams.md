# Discover private teams

ID: posture/finding-rules-discover-private-teams
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

When On, users can search for private teams. When they find a private team, they can request to join. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Teams" tab in the left panel by clicking on it. Click and navigate to "Teams policies". Click on "Global (Org-wide default)" policy. Toggle the "Discover private teams" to recommended value. Click on "Save".
