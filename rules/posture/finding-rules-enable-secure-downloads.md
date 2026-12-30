# Enable Secure Downloads

ID: posture/finding-rules-enable-secure-downloads
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Requires agents to enforce sign-in for attachments, preventing unauthorized access. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log in to Zendesk Admin Center. Go to Objects and rules → Tickets → Ticket settings. Scroll to the 'Attachments' section. Enable the checkbox for 'Enable secure downloads'. If messaging is used, also enable 'Enable secure downloads in messaging'. Click Save.
