# SSO guest exclusions

ID: posture/finding-rules-sso-guest-exclusions
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Organization can maintain list of guest users who are excluded from SSO guest sign up method. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Log into the application. Click on 'Manage Organization' in the top right corner. Click on 'Security' from the left panel and click on the 'SSO settings' option. Navigate to 'Allow sign in with email and password' and go to 'Allow users to sign in with email and password and bypass SSO' Click on the 'Enable' button. Select the suggested value for the 'SSO guest exclusions' checkbox. Click on the 'Save' button.
