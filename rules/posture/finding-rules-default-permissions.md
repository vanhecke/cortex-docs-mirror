# Default Permissions

ID: posture/finding-rules-default-permissions
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Users with the User Access Manage permission can always add members, remove members, and override this setting for any team. Users with the Teams Manage permission can always edit team details and override this setting for any team. Recommended Value: Should be equal to [ user_access_manage ]

## Response

Remediation Instructions: On the team directory page, click Teams Settings. Select one of the options under Default Permissions. Click save.
