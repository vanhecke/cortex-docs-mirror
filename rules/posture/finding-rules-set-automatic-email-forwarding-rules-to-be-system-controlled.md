# Set automatic email forwarding rules to be system controlled

ID: posture/finding-rules-set-automatic-email-forwarding-rules-to-be-system-controlled
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Set automatic email forwarding rules to be controlled by the system to prevent unauthorized forwarding. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Ensure that all users have an assigned outbound anti-spam policy with the ‘Automatic forwarding rules’ option set to recommended values which is “Automatic – System-controlled” or to “Off - Forwarding is disabled”, by either updating your existing policies or creating new ones.
