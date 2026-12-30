# Allow Salesforce Authenticator only for users with the Lightning Login User permission

ID: posture/finding-rules-allow-salesforce-authenticator-only-for-users-with-the-lightning-login-user-permission
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

If enabled (true), only users with the Lightning Login User permission can log in with Salesforce Authenticator instead of a password. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: From the Setup page search 'Session Settings' in the quick find box and go to it. Set the suggested value for the 'Allow only for users with the Lightning Login User permission' check box. Click 'save' at the bottom of the page.
