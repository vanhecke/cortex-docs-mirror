# OU with risky permissions

ID: posture/detection-rules-ou-with-risky-permissions
Severity: High
Type: Detection
Tactics: TA0004 (TA0004) (TA0004), TA0003 (TA0003) (TA0003)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies Organizational Units with dangerous permissions granted to non-privileged identities. Risky OU permissions can be abused to modify GPO links, move objects, or take control of OU contents.

## Response

Review and remove dangerous permissions on the Organizational Unit. Only authorized administrators should have write or modify access to OUs.
