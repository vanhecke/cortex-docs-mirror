# Enable Tags on Tickets

ID: posture/finding-rules-enable-tags-on-tickets
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Allows tagging of tickets; disable if tagging could reveal sensitive metadata. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Log in to Zendesk Admin Center. Go to Objects and rules → Tickets → Ticket settings. Scroll to the 'Tags' section. Locate the setting 'Enable tags on tickets'. Optionally disable this if tags may expose sensitive internal information. Click Save.
