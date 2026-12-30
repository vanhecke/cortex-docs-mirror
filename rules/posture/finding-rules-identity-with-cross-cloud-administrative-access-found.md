# Identity With Cross-Cloud Administrative Access Found

ID: posture/finding-rules-identity-with-cross-cloud-administrative-access-found
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies identities that hold administrative access across multiple cloud providers through trust relationships or workload identity federation, such as GCP service accounts trusted by AWS IAM roles with administrative permissions via accounts.google.com. If the identity is compromised in one cloud environment, an attacker can pivot across cloud boundaries and gain administrative control over resources in the connected cloud provider.
