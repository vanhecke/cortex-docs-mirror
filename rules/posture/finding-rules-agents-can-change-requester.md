# Agents Can Change Requester

ID: posture/finding-rules-agents-can-change-requester
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Controls if agents can change the ticket requester, prevents impersonation. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Log in to Zendesk Admin Center. Go to Objects and rules → Tickets → Ticket settings. Scroll to the 'Agents can change requester' section. Uncheck the checkbox to disable agents from changing the requester. Click Save.
