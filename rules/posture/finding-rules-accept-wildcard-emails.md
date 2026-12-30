# Accept Wildcard Emails

ID: posture/finding-rules-accept-wildcard-emails
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Allows ticket creation from any variation of the Zendesk support email. Increases risk of spam and impersonation. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Log in to Zendesk Admin Center. Go to Channels → Email. Scroll to 'Accept wildcard emails'. Uncheck the box to disable. Click Save.
