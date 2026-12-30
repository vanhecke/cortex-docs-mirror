# Show organization tab for users

ID: posture/finding-rules-show-organization-tab-for-users
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

When On, users see the Organization tab in their personal chat in Teams. The Organization tab shows the organizational hierarchy as defined in Microsoft Entra ID. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Teams" tab in the left panel by clicking on it. Click and navigate to "Teams settings". Scroll down to "Organization" section and expand by clicking on it. Toggle the "Show Organization tab for users" to recommended value. Click on "Save".
