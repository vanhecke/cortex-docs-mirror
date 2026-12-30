# User With Unused Permissions Found

ID: posture/finding-rules-user-with-unused-permissions-found
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies users that have permissions which were not used for 90 days or more across administrative, configuration, list, write, and read access levels. Following the principle of least privilege and removing unused permissions reduces the attack surface and potential blast radius if the user identity is compromised.
