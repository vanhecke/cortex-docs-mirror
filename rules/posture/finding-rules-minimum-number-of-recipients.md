# Minimum number of recipients

ID: posture/finding-rules-minimum-number-of-recipients
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Includes recipients in the 'To,' 'Cc,' and 'Bcc' fields. While you might be able to attempt to send to more than 100 recipients, many mail systems will reject the message or deliver it inconsistently. Recommended Value: At most [ 2500 ]

## Response

Remediation Instructions: Log in to 'Exchange admin center'. Navigate to 'Settings' page from left panel. Click on 'Mail flow' setting name. On the 'Mail flow settings' panel, select suggested value for 'Minimum number of recipients' under 'Reply-all Storm Protection' section. Click on 'Save'.
