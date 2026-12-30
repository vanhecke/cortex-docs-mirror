# Govern Okta Admin Roles

ID: posture/finding-rules-govern-okta-admin-roles
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Adopt a zero-trust standing privilege model for your organization by allowing users to request time-bound access to Okta admin roles and periodically review their admin access. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: In the Admin Console, go to Settings > Features. All features that your organization is eligible to use, based on your subscription, are listed. Select whether you want to auto-enroll your organization in all future Early Access features. You'll receive an email when your organization is auto-enrolled in an EA feature, or if the auto-enrollment fails. Auto-enrollment also includes Early Access features with known limitations and do not immediately prompt you to view or accept the limitations. Verify any features that have dependencies or limitations. To enable certain features, you may need to remove any listed dependencies or restrictions. Click on the toggle button next to "Govern" Okta Admin Roles to enable.
