# Enable multi-factor authentication (MFA) for Atlassian

ID: posture/finding-rules-enable-multi-factor-authentication-mfa-for-atlassian
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Enable multi-factor authentication (MFA) to add an extra layer of security by requiring additional verification beyond just a password. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: To require two-step verification from an authentication policy: Go to admin.atlassian.com. Select your organization if you have more than one. Select Security > Authentication policies. Select Edit for the policy you want to modify. On the Settings page, select Mandatory for "Two-step verification". All policies must be configured this way to comply.
