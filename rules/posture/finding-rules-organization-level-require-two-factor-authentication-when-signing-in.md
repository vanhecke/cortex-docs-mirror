# Organization level: Require two-factor authentication when signing in

ID: posture/finding-rules-organization-level-require-two-factor-authentication-when-signing-in
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

2FA adds an extra layer of security to online profiles, going beyond just username and password. Enterprise Company Admins can mandate an additional proof of identity when users access their organization's Miro subscription. This requirement is applicable for all logins using email and password. For companies utilizing SSO, 2FA specifically includes external collaborators; for organizations without SSO, it extends to all users. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log into the application. Click on the 'profile icon' from the top right corner. Click on the 'Admin Console' menu. In the Admin panel, click on 'Security' from the left-hand menu. Navigate to the 'Authentication' section under Security settings. Scroll down to the 'Two-factor authentication (2FA)' section. Toggle the 'Require two-factor authentication when signing in' option as per the suggested value.
