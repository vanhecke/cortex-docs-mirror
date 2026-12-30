# Set a daily message limit

ID: posture/finding-rules-set-a-daily-message-limit
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Implement a daily message limit to prevent spam and bulk email abuse. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Ensure that all users have an assigned outbound anti-spam policy with the ‘Maximum recipient limit per day’ option set to recommended values which is 1000 or lower, by either updating your existing policies or creating new ones.
