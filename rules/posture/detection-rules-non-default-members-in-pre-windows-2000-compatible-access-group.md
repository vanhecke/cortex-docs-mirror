# Non-default members in Pre-Windows 2000 Compatible Access group

ID: posture/detection-rules-non-default-members-in-pre-windows-2000-compatible-access-group
Severity: Low
Type: Detection
Tactics: TA0007 (TA0007) (TA0007)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies when the Pre-Windows 2000 Compatible Access group has members other than the default 'Authenticated Users' group. Adding additional members to this group grants them read access to Active Directory objects that may contain sensitive information. This is often done for legacy application compatibility but should be reviewed and minimized.

## Response

Review the members of the Pre-Windows 2000 Compatible Access group and remove any that are not required for legacy application compatibility. The default configuration should only include 'Authenticated Users'. Document any exceptions that are required for business purposes.
