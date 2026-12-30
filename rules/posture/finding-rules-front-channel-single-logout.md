# Front-channel Single Logout

ID: posture/finding-rules-front-channel-single-logout
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

The Single Logout (SLO) feature allows a user to sign out of an SLO-participating app on their device and end their Okta session; the user is then automatically signed out of all other SLO-participating apps on other devices. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: In the Admin Console, go to Settings > Features. All features that your organization is eligible for and is based on your subscription are listed. Select whether you want to auto-enroll your organisation in all future Early Access features. You'll receive an email when your organisation is auto-enrolled in an EA feature or if the auto-enrolment fails. Auto-enrolment also includes Early Access features with known limitations and don't immediately prompt you to view or accept the limitations. Verify any features that have dependencies or limitations; to enable certain features, you may need to remove any listed dependencies or restrictions. Click on the toggle button next to "Front-channel Single Logout" to enable.
