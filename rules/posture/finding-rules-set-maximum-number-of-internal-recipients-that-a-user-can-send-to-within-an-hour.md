# Set maximum number of internal recipients that a user can send to within an hour

ID: posture/finding-rules-set-maximum-number-of-internal-recipients-that-a-user-can-send-to-within-an-hour
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Set a maximum number of internal recipients that a user can send to within an hour to control email flow. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Ensure that all users have an assigned outbound anti-spam policy with the ‘Restrict sending to internal recipients (per hour)’ option set to recommended values which is 1000 or lower, by either updating your existing policies or creating new ones.
