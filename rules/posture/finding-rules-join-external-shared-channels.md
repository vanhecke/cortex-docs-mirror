# Join external shared channels

ID: posture/finding-rules-join-external-shared-channels
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

When On, users and teams can be invited to external shared channels, if Microsoft Entra cross-tenant access settings are configured. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Log into the Microsoft Teams Admin portal (https://admin.teams.microsoft.com). Expand 'Teams' from left panel. Click on 'Team policies'. Click on 'Global (Org-wide default)' policy name. Toggle the 'Join external shared channels' to suggested value. Click on 'Apply' button.
