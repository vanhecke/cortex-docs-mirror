# Grace period for device assurance

ID: posture/finding-rules-grace-period-for-device-assurance
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Configure the device assurance remediation window, so that users can fix failing conditions to prevent lockout. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: In the Admin Console, go to Settings > Features. All features that your organization is eligible to use, based on your subscription, are listed. Select whether you want to auto-enroll your organization (org) in all future Early Access features. You'll receive an email when your org is auto-enrolled in an EA feature, or if the auto-enrollment fails. Auto-enrollment also includes Early Access features with known limitations; do not immediately prompt you to view or accept these limitations. Verify any features that have dependencies or limitations. To enable certain features, you may need to remove any listed dependencies or restrictions. Click on the toggle button next to "Grace Period" for device assurance to enable.
