# Deletion Schedules

ID: posture/finding-rules-deletion-schedules
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Automates removal of users, tickets, and attachments based on lifecycle and compliance policies. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log in to your Zendesk instance as an admin. Open Admin Center → People → Configuration → Deletion Schedules. Enable automatic deletion for: End users flagged for removal, Closed tickets after X days, Unassociated attachments Set appropriate retention periods (e.g., 30-90 days) based on your data policy. Click Save to activate the deletion schedule.
