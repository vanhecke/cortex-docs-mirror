# Private Ticket Groups (Enterprise only)

ID: posture/finding-rules-private-ticket-groups-enterprise-only
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Limits access to sensitive tickets based on group membership. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Log in to your Zendesk instance as an admin. Open Admin Center → People → Team → Groups. Create a new group or edit an existing one to restrict access. Assign only authorized agents to groups handling sensitive tickets. Configure ticket routing rules to ensure private data stays within these groups. Review group assignments periodically.
