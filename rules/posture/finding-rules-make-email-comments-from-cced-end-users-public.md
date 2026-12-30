# Make Email Comments from CCed End Users Public

ID: posture/finding-rules-make-email-comments-from-cced-end-users-public
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Controls if CCed users email replies are publicly visible, reducing unauthorized data exposure. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Log in to Zendesk Admin Center. Go to Objects and rules → Tickets → Ticket settings. Scroll to the 'Attachments' section. Locate the setting 'Make email comments from CCed end users public'. Uncheck this option to prevent public visibility. Click Save.
