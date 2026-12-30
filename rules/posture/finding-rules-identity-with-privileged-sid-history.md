# Identity with privileged SID history

ID: posture/finding-rules-identity-with-privileged-sid-history
Severity: Informational
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies accounts that have privileged SIDs in their sIDHistory attribute. Attackers may inject privileged SIDs into this attribute to grant an account elevated rights without adding it to privileged groups.
