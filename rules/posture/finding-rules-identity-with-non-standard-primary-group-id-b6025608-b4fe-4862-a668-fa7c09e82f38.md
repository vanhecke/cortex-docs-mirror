# Identity with non-standard primary group ID

ID: posture/finding-rules-identity-with-non-standard-primary-group-id-b6025608-b4fe-4862-a668-fa7c09e82f38
Severity: Informational
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies user and computer accounts with non-standard Primary Group IDs (PGIDs). The primarygroupid attribute stores group membership that is not reflected in the member/memberOf attributes. Non-default PGIDs can hide group membership and may be used by attackers to escalate privileges or evade auditing.
