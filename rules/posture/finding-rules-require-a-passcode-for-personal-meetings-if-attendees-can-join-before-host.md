# Require a passcode for Personal Meetings if attendees can join before host

ID: posture/finding-rules-require-a-passcode-for-personal-meetings-if-attendees-can-join-before-host
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Require a passcode for Personal Meetings if attendees can join before host. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Go to your Zoom settings (zoom.us). Go to Account Management, then Account Settings. Find the "Personal Meeting ID" section. Check the box next to "Require a passcode". This will enforce a passcode for your Personal Meeting Room (PMI). If the "Enable Join Before Host" option is enabled (also within the Personal Meeting ID section), a passcode will always be required, even if you didn't explicitly check the "Require a passcode" box. This is because allowing participants to join before the host inherently creates a security gap that a passcode addresses.
