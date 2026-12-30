# Team member Password Security

ID: posture/finding-rules-team-member-password-security
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This setting defines the complexity rules and expiry for team member passwords. Recommended Value: Should be equal to [ Recommended ]

## Response

Remediation Instructions: Log in to your Zendesk instance as an admin. Open the Admin Center from the top-right product tray. Navigate to Account → Security → Team member authentication. Under Password Policy, set the minimum length to 12 characters. Enable requirements for uppercase, lowercase, digits, and symbols. Enable breached password detection checkbox. Click Save to apply changes.
