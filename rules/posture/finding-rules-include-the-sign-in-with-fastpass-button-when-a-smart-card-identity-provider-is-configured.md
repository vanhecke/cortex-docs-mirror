# Include the Sign in with FastPass button when a Smart Card Identity Provider is configured

ID: posture/finding-rules-include-the-sign-in-with-fastpass-button-when-a-smart-card-identity-provider-is-configured
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Displays both "Sign in with FastPass" and "Sign in with PIV/CAC" buttons in the Sign in Widget when a Smart Card Identity Provider is configured. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: In the Admin Console, go to Settings > Features. All features that your organization is eligible to use, based on your subscription, are listed. Select whether you want to auto-enroll your organization (org) in all future Early Access features. You'll receive an email when your org is auto-enrolled in an EA feature, or if the auto-enrollment fails. Auto-enrollment also includes Early Access features with known limitations; they don't immediately prompt you to view or accept the limitations. Verify any features that have dependencies or limitations. To enable certain features, you may need to remove any listed dependencies or restrictions. Click on the toggle button next to "Include the Sign in with FastPass" button when a Smart Card Identity Provider is configured to enable.
