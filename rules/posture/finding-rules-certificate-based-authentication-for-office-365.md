# Certificate-based Authentication for Office 365

ID: posture/finding-rules-certificate-based-authentication-for-office-365
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Certificate-based authentication for Office 365 allows users to securely authenticate to their hybrid or pure Azure AD-joined devices using a smart card, providing a unified, single sign-on (SSO) experience across all supported Microsoft applications. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: In the Admin Console, go to Settings > Features. All features that your organization is eligible for, based on your subscription, are listed. Select whether you want to auto-enroll your organization in all future Early Access features. You'll receive an email when your organization is auto-enrolled in an EA feature, or if the auto-enrollment fails. Auto-enrollment also includes Early Access features with known limitations; they do not immediately prompt you to view or accept the limitations. Verify any features that have dependencies or limitations. To enable certain features, you may need to remove any listed dependencies or restrictions. Click on the toggle button next to Certificate-based Authentication for Office 365 to enable.
