# Set action to take on spam detection

ID: posture/finding-rules-set-action-to-take-on-spam-detection
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Define actions to take on spam detection to manage and mitigate spam. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Ensure that all users have an assigned inbound anti-spam policy with the ‘Spam message action’ option set to “Move message to Junk Email folder” or “Quarantine message”, by either updating your existing policies or creating new ones.
