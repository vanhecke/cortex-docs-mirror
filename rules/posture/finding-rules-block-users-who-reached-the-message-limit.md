# Block users who reached the message limit

ID: posture/finding-rules-block-users-who-reached-the-message-limit
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Block users who have reached the message limit to prevent email abuse. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Ensure that all users have an assigned outbound anti-spam policy with the ‘Over limit action’ option set to recommended values which is “Restrict the user from sending mail”, by either updating your existing policies or creating new ones.
