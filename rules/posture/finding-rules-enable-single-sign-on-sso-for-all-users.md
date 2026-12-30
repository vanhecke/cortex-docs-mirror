# Enable Single Sign On (SSO) for All Users

ID: posture/finding-rules-enable-single-sign-on-sso-for-all-users
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This setting allows enforcement of SSO so that all organization members must authenticate via an identity provider (IdP). Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log into the application. Click on the 'Admin Console' at the bottom left corner. Click on 'Enterprise Settings' in the left menu. Click on 'User Settings' under the navigation tab. Navigate to the 'Configure Single Sign On (SSO) for All Users' section. Enable the Toggle button for 'SSO test mode'. Select the suggested value for 'SSO required'. Click on 'save'.
