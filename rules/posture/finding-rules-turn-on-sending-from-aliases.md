# Turn on sending from aliases

ID: posture/finding-rules-turn-on-sending-from-aliases
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This feature allows employees to send emails from multiple addresses associated with their account, while receiving replies in their main inbox. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Log in to 'Exchange admin center'. Navigate to 'Settings' page from left panel. Click on 'Mail flow' setting name. On the 'Mail flow settings' panel, select suggested value for 'Turn on sending from aliases' under 'General' section. Click on 'Save'.
