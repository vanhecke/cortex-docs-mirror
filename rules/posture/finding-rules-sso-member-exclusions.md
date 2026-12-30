# SSO member exclusions

ID: posture/finding-rules-sso-member-exclusions
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Allows selected members in the organization to sign in with a username and password. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Log into the application. Click on 'Manage Organization' in the top right corner. Click on 'Security' from the left panel and click on the 'SSO settings' option. Navigate to 'Allow sign in with email and password' and click on the 'edit' button. Select the suggested value for 'Allow users to sign in with email and password and bypass SSO'. Click on the 'Save' button.
