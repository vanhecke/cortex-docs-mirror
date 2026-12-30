# Enable multi-factor authentication for Okta

ID: posture/finding-rules-enable-multi-factor-authentication-for-okta
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Enable multi-factor authentication (MFA) for Okta accounts to add an additional layer of security. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: In Okta's dashboard - Go to Security > Multifactor panel. Go to "Factor Enrollment" and select "Add Multifactor Policy". Note: In order to comply, you must configure default policies as "required" ("optional" is not sufficient).
