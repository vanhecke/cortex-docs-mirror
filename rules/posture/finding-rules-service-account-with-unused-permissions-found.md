# Service Account With Unused Permissions Found

ID: posture/finding-rules-service-account-with-unused-permissions-found
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies service accounts, roles, managed identities, and service principals with permissions unused for 90 days or more across administrative, config, list, write, and read access levels. Removing unused permissions enforces least privilege and minimizes exposure if an identity is compromised.
