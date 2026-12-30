# Block duration

ID: posture/finding-rules-block-duration
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Tells for how long Domain, email address, or file is prohibited from being used or accessed. By default, block entries for these items expire after 30 days. Blocks for IP addresses and spoofed senders typically never expire. Recommended Value: At least [ 12 ]

## Response

Remediation Instructions: Log in to 'Exchange admin center'. Navigate to 'Settings' page from left panel. Click on 'Mail flow' setting name. On the 'Mail flow settings' panel, select suggested value for 'Block duration' under 'Reply-all Storm Protection' section. Click on 'Save'.
