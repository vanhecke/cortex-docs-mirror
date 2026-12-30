# Allow users to change their display name

ID: posture/finding-rules-allow-users-to-change-their-display-name
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Users will be able to change their display name to something other than the one from their Okta account. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Log into the application. Click on 'Manage Organization' in the top right corner. Click on 'Security' from the left panel and click on the 'SSO settings' option. Navigate to 'Allow users to change their display name' and click on the 'Disable' button. Deselect the suggested value for 'Allow users to change their display name'.
