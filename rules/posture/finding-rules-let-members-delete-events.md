# Let Members Delete Events

ID: posture/finding-rules-let-members-delete-events
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This setting allows members to delete events (including the delete & discard action) by granting them the event:admin scope. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Log into the application. Navigate to settings in the left panel. Select 'General settings' under the organization. Navigate 'Let Members Delete Events' under membership. Toggle 'Let Members Delete Events' button to the suggested value.
