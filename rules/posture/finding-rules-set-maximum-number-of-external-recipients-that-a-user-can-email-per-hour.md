# Set maximum number of external recipients that a user can email per hour

ID: posture/finding-rules-set-maximum-number-of-external-recipients-that-a-user-can-email-per-hour
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Set a maximum number of external recipients that a user can email per hour to prevent spam and abuse. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Ensure that all users have an assigned outbound anti-spam policy by setting the ‘Restrict sending to external recipients (per hour)’ option to a recommended values which is 500 or lower, by either updating your existing policies or creating new ones.
