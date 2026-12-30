# Enable Single Sing On (SSO) for Atlassian

ID: posture/finding-rules-enable-single-sing-on-sso-for-atlassian
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Enable Single Sign-On (SSO) to allow users to access multiple applications with a single set of login credentials, enhancing convenience and security. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Copy details from your identity provider to your Atlassian organization Go to admin.atlassian.com. Select your organization if you have more than one. Select Security > Identity providers. Select your identity provider Directory. Select Set up SAML single sign-on. Add SAML details. Save SAML configuration.
