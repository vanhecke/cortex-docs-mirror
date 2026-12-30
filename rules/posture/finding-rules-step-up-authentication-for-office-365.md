# Step-up authentication for Office 365

ID: posture/finding-rules-step-up-authentication-for-office-365
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Enables customers to dynamically prompt for Okta MFA when needed, without requiring MFA to be configured within the Okta App Assurance policy. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: In the Admin Console, go to Settings > Features. All features that your organization is eligible to use, based on your subscription, are listed. Select whether you want to auto-enroll your org in all future Early Access features. You will receive an email when your org is auto-enrolled in an EA feature, or if the auto-enrollment fails. Auto-enrollment also includes Early Access features with known limitations; they do not immediately prompt you to view or accept these limitations. Verify any features that have dependencies or limitations; to enable certain features, you may need to remove any listed dependencies or restrictions. Click on the toggle button next to Step-up authentication for Office 365 to enable.
