# Same-Device Enrollment for Okta FastPass

ID: posture/finding-rules-same-device-enrollment-for-okta-fastpass
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

End-users will be prompted to enroll in the same device if the organization is using Okta FastPass; the enrollment process is more seamless when prompting the user to install and set up Okta Verify with fewer steps. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: In the Admin Console, go to Settings > Features. All features that your organization is eligible to use, based on your subscription, are listed. Select whether you want to auto-enroll your org in all future Early Access features. You'll receive an email when your org is auto-enrolled into an EA feature, or if auto-enrollment fails. Auto-enrollment also includes Early Access features with known limitations and don't immediately prompt you to view or accept the limitations. Verify any features that have dependencies or limitations; to enable certain features, you may need to remove any listed dependencies or restrictions. Click on the toggle button next to Same-Device Enrollment for Okta FastPass to enable.
