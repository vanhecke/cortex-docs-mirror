# Authentication methods

ID: posture/finding-rules-authentication-methods
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Use this policy to configure the authentication methods your users may register and use. If a user is in scope for a method, they may use it to authenticate and for password reset. Recommended Value: At least [ 1 ]

## Response

Remediation Instructions: Log into the application. Click on 'Microsoft Entra ID' under 'Azure Services'. Click on 'Security' from left menu. Click on 'Authentication methods' from left menu. Enable atleast one authentication method with target set to 'All users'. Click on save button.
