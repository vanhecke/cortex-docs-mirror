# Require identity verification during multi-factor authentication (MFA) registration

ID: posture/finding-rules-require-identity-verification-during-multi-factor-authentication-mfa-registration
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Requires users to confirm their identities to add a two-factor authentication method, such as Salesforce Authenticator, instead of requiring a relogin as before. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: From the Setup page search 'Session Settings' in the quick find box and go to it. In the 'Multi-Factor Authentication' section set the suggested value for the 'Require identity verification during multi-factor authentication (MFA) registration' check box. Click 'save' at the bottom of the page.
