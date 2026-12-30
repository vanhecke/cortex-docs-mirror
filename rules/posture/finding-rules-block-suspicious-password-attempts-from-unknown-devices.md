# Block suspicious password attempts from unknown devices

ID: posture/finding-rules-block-suspicious-password-attempts-from-unknown-devices
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

When this feature is enabled, your organization (org) blocks suspicious password attempts from unknown devices. Users who sign in to Okta with devices they've used before aren't locked out if another device, known to them personally or previously used by their account, causes a lockout. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: In the Admin Console, go to Security > General. In the "Protect against password-based attacks" section, click "Edit". Select "Enabled" from the "Block suspicious password attempts from unknown devices" dropdown menu to enable this feature, or select "Disabled" to disable it. Click "Save".
