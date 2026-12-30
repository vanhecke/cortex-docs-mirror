# Anonymous networks

ID: posture/finding-rules-anonymous-networks
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Detects access from Tor, VPNs, or anonymizers. Admins can warn, block, or challenge these sessions. Useful to prevent identity obfuscation. Recommended Value: Should be equal to [ Require MFA or passwordless authentication every time ]

## Response

Remediation Instructions: Log in to the Cisco Admin Portal using your administrator credentials. Click on Policies in the navigation menu. Navigate to the Anonymous Networks section. Select Require 2FA or passwordless authentication even if it would normally be skipped to enforce strong authentication. Save the changes to apply the policy.
