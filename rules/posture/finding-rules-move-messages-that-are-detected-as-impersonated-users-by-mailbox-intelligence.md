# Move messages that are detected as impersonated users by mailbox intelligence

ID: posture/finding-rules-move-messages-that-are-detected-as-impersonated-users-by-mailbox-intelligence
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Set the phishing email level threshold at 2 or higher to manage phishing risks. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Ensure that all users have an assigned anti-phishing policy with the ‘Enable mailbox intelligence’ and ‘Enable intelligence for impersonation protection’ options enabled by either updating your existing policies or creating new ones. For those policies, ensure that the ‘If mailbox Intelligence detects an impersonated user’ option set to ‘Quarantine the message’ or ‘Move message to the recipients’ junk email folders’.
