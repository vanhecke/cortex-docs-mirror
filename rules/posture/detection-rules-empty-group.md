# Empty group

ID: posture/detection-rules-empty-group
Severity: Low
Type: Detection
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies Active Directory groups with no members. Empty groups should be reviewed and removed to reduce attack surface.

## Response

Review the empty group and determine if it is still needed. If the group is no longer required, delete it from Active Directory. If it should have members, add the appropriate users or groups.
