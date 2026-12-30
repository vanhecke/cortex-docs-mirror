# Require a verification check from

ID: posture/finding-rules-require-a-verification-check-from
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Check that everyone joining from outside the company is a real person. This will prevent unwanted guests. Recommended Value: Should be equal to [ AnonymousUsersAndUntrustedOrganizations ]

## Response

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Meetings" tab in the left panel by clicking on it. Click and navigate to "Meeting policies". Click on "Global (Org-wide default)" policy. Scroll to "Meeting join & lobby" section and click to expand. Use the dropdown "Require a verification check from" to select the recommended value. Click on "Save".
