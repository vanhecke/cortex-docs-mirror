# Turn off SMTP AUTH protocol for your organization

ID: posture/finding-rules-turn-off-smtp-auth-protocol-for-your-organization
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

The SMTP AUTH protocol is used for SMTP client email submissions, typically on TCP port 587. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log in to 'Exchange admin center'. Navigate to 'Settings' page from left panel. Click on 'Mail flow' setting name. On the 'Mail flow settings' panel, select suggested value for 'Turn off SMTP AUTH protocol for your organization' under 'Security' section. Click on 'Save'.
