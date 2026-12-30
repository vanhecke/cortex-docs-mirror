# Password expiry requirements for Okta

ID: posture/finding-rules-password-expiry-requirements-for-okta
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Set password expiry policies for Okta accounts to require periodic password changes, enhancing security. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: In Okta's dashboard - Go to Security > Authentication panel. Under the "Password" tab. Select "Edit" the policy and check the additional Password age options - Enforce password history for last [Minimum of 3] passwords. Minimum password age is [Minimum of one day]. Password expires after [Minimum of 180 days] days. Prompt user [Minimum of five days] days before password expires. Lock out user after [Maximum of 5 attempts] unsuccessful attempts. Account is automatically unlocked after [Minimum of 15] minutes
