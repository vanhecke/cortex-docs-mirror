# Set the email bulk complaint level (BCL) threshold to be 6 or lower

ID: posture/finding-rules-set-the-email-bulk-complaint-level-bcl-threshold-to-be-6-or-lower
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Set the email bulk complaint level (BCL) threshold to 6 or lower to manage email reputation. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Ensure that all users have an assigned inbound anti-spam policy with the ‘Bulk email spam action’ option enabled and the ‘Bulk email threshold’ option set to 6 or lower, by either updating your existing policies or creating new ones.
