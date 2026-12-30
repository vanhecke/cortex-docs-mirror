# Invite external users to shared channels

ID: posture/finding-rules-invite-external-users-to-shared-channels
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

When On, owners of a shared channel can invite external people in other Microsoft Entra organizations to join the channel, if Microsoft Entra cross-tenant access settings are configured. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Log into the Microsoft Teams Admin portal (https://admin.teams.microsoft.com). Expand 'Teams' from left panel. Click on 'Team policies'. Click on 'Global (Org-wide default)' policy name. Toggle the 'Invite external users to shared channels' to suggested value. Click on 'Apply' button.
