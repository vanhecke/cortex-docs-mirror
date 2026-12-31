# User With Unused Permissions Found
Sev: Low
Type: Finding
Cat: (uncategorized)
Module: CIEM
Assets: AWS_IAM_USER; AZURE_ACTIVE_DIRECTORY_USER; GOOGLE_DOMAIN_USERS; OCI_IAM_USER
Clouds: AWS; AZURE; GCP; OCI
FID: 40005542
FType: User with unused permissions found
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/user-with-unused-permissions-found

## Description

Identifies users that have permissions which were not used for 90 days or more across administrative, configuration, list, write, and read access levels. Following the principle of least privilege and removing unused permissions reduces the attack surface and potential blast radius if the user identity is compromised.
