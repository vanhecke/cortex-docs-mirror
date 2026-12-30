# Enable multi-factor authentication for Google (MFA)

ID: posture/finding-rules-enable-multi-factor-authentication-for-google-mfa
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Enable multi-factor authentication (MFA) for Google accounts to enhance security by requiring additional verification. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Ensure password expiry policy for Google Navigate to Google admin center http://admin.google.com/ Click Security > Password Management. Check Allow users to turn on 2-Step Verification. Check On under Enforcement. Click Save. Follow steps 3-4 for every organizational unit.
