# Enable Lightning Login

ID: posture/finding-rules-enable-lightning-login
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

If enabled (true), users can use Lightning Login (Salesforce Authenticator) to log in instead of a password. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: From the Setup page search 'Session Settings' in the quick find box and go to it. Set the suggested value for the 'Allow Lightning Login' check box. Click 'save' at the bottom of the page.
