# Enable reply-all storm protection

ID: posture/finding-rules-enable-reply-all-storm-protection
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Feature that helps prevent the chaotic spread of emails when a user accidentally uses the 'Reply All' button on an email sent to a large distribution list. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log in to 'Exchange admin center'. Navigate to 'Settings' page from left panel. Click on 'Mail flow' setting name. On the 'Mail flow settings' panel, select suggested value for 'Enable reply-all storm protection' under 'Reply-all Storm Protection' section. Click on 'Save'.
