# Set action to take on high confidence phishing detection

ID: posture/finding-rules-set-action-to-take-on-high-confidence-phishing-detection
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Define actions to take on high confidence phishing detection to mitigate phishing risks. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Ensure that all users have an assigned inbound anti-spam policy with the ‘High confidence phishing message action’ option set to “Quarantine message”, by either updating your existing policies or creating new ones.
