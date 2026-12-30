# Account Assumption

ID: posture/finding-rules-account-assumption
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Allows or blocks agents from assuming other user identities. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Log in to your Zendesk instance as an admin. Open Admin Center → Account → Security → Advanced → Account Assumption. Locate the setting labeled 'Allow account assumption'. Uncheck the box to disable this feature. Click Save to enforce the restriction.
