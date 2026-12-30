# Quarantine messages that are detected from impersonated users

ID: posture/finding-rules-quarantine-messages-that-are-detected-from-impersonated-users
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Quarantine messages detected from impersonated users to enhance email security. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Ensure that all users have an assigned anti-phishing policy with the ‘Enable users to protect’ option selected, and the ‘If message is detected as an impersonated user’ option set to ‘Quarantine the message’, by either updating your existing policies or creating new ones.
