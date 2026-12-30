# Minimum number of reply-alls

ID: posture/finding-rules-minimum-number-of-reply-alls
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Response email is sent to everyone included in the original email's 'To' and 'Cc' fields, along with the original sender. Recommended Value: At most [ 10 ]

## Response

Remediation Instructions: Log in to 'Exchange admin center'. Navigate to 'Settings' page from left panel. Click on 'Mail flow' setting name. On the 'Mail flow settings' panel, select suggested value for 'Minimum number of reply-alls' under 'Reply-all Storm Protection' section. Click on 'Save'.
