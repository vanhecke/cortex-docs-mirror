# Hardware Tokens

ID: posture/finding-rules-hardware-tokens
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Physical device-based MFA; strong security but disabled here, removing this physical factor. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Log in to the Cisco Admin Portal using your administrator credentials. Navigate to Users > Administrators > Administrator Login Settings. Find the Hardware Tokens option. Ensure the checkbox or toggle for Hardware Tokens is disabled. Click Save.
