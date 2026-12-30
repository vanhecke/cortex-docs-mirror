# Enable Automatic Ticket Tagging

ID: posture/finding-rules-enable-automatic-ticket-tagging
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Auto-tags based on content; can surface sensitive info automatically. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Log in to Zendesk Admin Center. Go to Objects and rules → Tickets → Ticket settings. Scroll to the 'Tags' section. Locate the setting 'Enable automatic ticket tagging'. Optionally disable this setting to avoid unintentional exposure of sensitive content. Click Save.
