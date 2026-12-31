# Identity With Cross-Cloud Administrative Access Found
Sev: High
Type: Finding
Cat: (uncategorized)
Module: CIEM
Assets: GOOGLE_CLOUD_IAM_SERVICE_ACCOUNT
Clouds: GCP
FID: 40005544
FType: Identity with cross-cloud administrative access found
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/identity-with-cross-cloud-administrative-access-found

## Description

Identifies identities that hold administrative access across multiple cloud providers through trust relationships or workload identity federation, such as GCP service accounts trusted by AWS IAM roles with administrative permissions via accounts.google.com. If the identity is compromised in one cloud environment, an attacker can pivot across cloud boundaries and gain administrative control over resources in the connected cloud provider.
