# Service Account With Unused Permissions Found
Sev: Low
Type: Finding
Cat: (uncategorized)
Module: CIEM
Assets: ACTIVE_DIRECTORY_SERVICE_PRINCIPAL_APP; AWS_IAM_ROLE; AZURE_MANAGED_IDENTITY_USER_ASSIGNED_IDENTITIES; GOOGLE_CLOUD_IAM_SERVICE_ACCOUNT
Clouds: AWS; AZURE; GCP
FID: 40005543
FType: Service account with unused permissions found
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/service-account-with-unused-permissions-found

## Description

Identifies service accounts, roles, managed identities, and service principals with permissions unused for 90 days or more across administrative, config, list, write, and read access levels. Removing unused permissions enforces least privilege and minimizes exposure if an identity is compromised.
